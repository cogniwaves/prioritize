# 🎯 CLAUDE.md - Guide de Développement Complet Prioritize

**Version:** 2.2 | **Date:** 2025-08-01 | **Statut:** Phase 2.2 Complète ✅

## 📋 Vue d'Ensemble du Projet

**Prioritize** est une application SaaS multi-tenant complète de priorisation de projets utilisant une matrice d'évaluation interactive. L'architecture moderne combine un backend API Node.js/Express avec authentification Auth0 et un frontend React moderne avec synchronisation API.

### 🏆 Statut Actuel
- **Backend API**: ✅ Complet (24 endpoints RESTful)
- **Base de données**: ✅ PostgreSQL multi-tenant avec RLS
- **Frontend**: ✅ React + Material-UI avec synchronisation API
- **Authentication**: ✅ Auth0 intégré avec JWT
- **Frontend-Backend Sync**: ✅ Remplacement localStorage par API
- **Tests**: ✅ Jest + Testing Library
- **Documentation**: ✅ Complète + Schema DB

---

## 🛠️ Stack Technologique

### Backend
- **Runtime**: Node.js 18+ avec Express.js
- **Base de données**: PostgreSQL avec Row Level Security (RLS)
- **Authentication**: Auth0 JWT + JWKS validation
- **ORM**: Queries SQL natives optimisées
- **Tests**: Jest + Supertest
- **Container**: Docker Compose

### Frontend
- **Framework**: React 19 + Vite
- **UI Library**: Material-UI 7.2
- **State Management**: Context + Custom Hooks + API Integration
- **Routing**: React Router v7
- **Build**: Vite avec optimisations bundle
- **Tests**: Jest + React Testing Library

### DevOps & Outils
- **Linting**: ESLint v9 + Security plugin  
- **Package Manager**: npm
- **Git**: Feature branches + PR workflow
- **Scripts**: Automation bash pour features

---

## 📁 Architecture du Projet

```
/home/poiqwepoi/PROJETS/prioritize/
├── backend/                    # API Node.js/Express
│   ├── src/
│   │   ├── controllers/        # 5 controllers principaux
│   │   ├── middleware/         # Auth, errors, organization context
│   │   ├── routes/            # 8 routes API + debug routes
│   │   ├── config/            # Database config
│   │   └── index.js           # Server principal
│   ├── scripts/               # Scripts utilitaires et reset
│   └── package.json           # Dependencies backend
├── database/                  # Schema et documentation
│   └── SCHEMA_DOCUMENTATION.md # Documentation complète du schéma
├── src/                       # Frontend React
│   ├── components/            # Composants réutilisables
│   │   ├── auth/              # Auth0 integration
│   │   ├── AppWithData.jsx    # Wrapper API data
│   │   └── AppHeader.jsx      # Header avec sélecteur organisation
│   ├── contexts/              # React Contexts
│   │   └── OrganizationContext.jsx # Gestion multi-tenant
│   ├── hooks/                 # Custom hooks
│   │   ├── useAuth.js         # Hook authentification Auth0
│   │   └── useAppDataAPI.js   # Hook synchronisation API
│   ├── services/              # Services API
│   │   └── api.js             # Client API avec interceptors
│   ├── features/              # Architecture feature-based (existante)
│   │   ├── criteria/          # Gestion critères
│   │   ├── projects/          # Gestion projets
│   │   ├── evaluation/        # Matrice d'évaluation
│   │   └── results/           # Calculs et résultats
│   ├── shared/                # Composants et hooks partagés
│   └── App.jsx                # Application principale
├── docs/                      # Documentation complète
├── scripts/                   # Scripts d'automation
├── package.json               # Frontend dependencies
├── docker-compose.yml         # Infrastructure locale
└── prioritize/                # [HISTORIQUE - NE PAS MODIFIER]
```

---

## 🚀 Commandes Essentielles

### Installation et Démarrage
```bash
# Installation complète
cd /home/poiqwepoi/PROJETS/prioritize
npm install                    # Frontend dependencies
cd backend && npm install      # Backend dependencies

# Base de données
docker-compose up -d           # PostgreSQL sur port 5432

# Démarrage développement
npm run dev                    # Frontend (port 5173)
cd backend && npm run dev      # Backend (port 3001)

# Tests
npm test                       # Frontend tests
cd backend && npm test         # Backend tests

# Linting et Build
npm run lint                   # ESLint check
npm run build                  # Production build
```

### Commandes de Debug/Reset (Développement uniquement)
```bash
# Reset utilisateur spécifique
curl -X DELETE http://localhost:3001/api/debug/reset-user/email@example.com

# Reset toutes les données
curl -X DELETE http://localhost:3001/api/debug/reset-all-organizations
```

---

## 🎯 Phases de Développement par Agents Claude

### Phase 1: Backend API (TERMINÉE ✅)

**Agents utilisés**: `nodejs-expert`, `postgres-expert`, `jwt-expert`

#### 1.1 Setup Infrastructure
- ✅ Configuration Express.js avec middlewares sécurisés
- ✅ Connexion PostgreSQL avec pool de connexions
- ✅ Docker Compose pour environnement de développement

#### 1.2 Authentification & Sécurité
- ✅ Intégration Auth0 JWT validation
- ✅ Middleware d'authentification avec JWKS
- ✅ Row Level Security (RLS) sur toutes les tables
- ✅ Validation des entrées avec express-validator

#### 1.3 API Endpoints (24 endpoints)
- ✅ **Organizations**: CRUD + setup multi-tenant
- ✅ **Users**: Gestion utilisateurs + profils
- ✅ **Projects**: CRUD projets
- ✅ **Criteria**: CRUD critères avec pondération
- ✅ **Evaluations**: Matrice d'évaluation complète

#### 1.4 Base de Données
- ✅ Schema multi-tenant avec 6 tables principales
- ✅ Relations optimisées avec foreign keys
- ✅ Index composés pour performance

#### 1.5 Tests & Documentation
- ✅ Documentation API complète
- ✅ Documentation schéma base de données

### Phase 2: Frontend React (TERMINÉE ✅)

**Agents utilisés**: `react-expert`, `typescript-expert`

#### 2.1 Auth0 Integration (TERMINÉE ✅)
- ✅ Configuration Auth0 SDK React
- ✅ Routes protégées avec AuthGuard
- ✅ Onboarding nouveaux utilisateurs avec setup
- ✅ Context multi-organisation avec OrganizationProvider

#### 2.2 Frontend-Backend Synchronization (TERMINÉE ✅)
- ✅ Remplacement localStorage par API backend
- ✅ Hook useAppDataAPI pour synchronisation temps réel  
- ✅ Service API avec interceptors JWT et organization headers
- ✅ Context OrganizationContext pour gestion multi-tenant
- ✅ Composant AppWithData pour wrapper API data
- ✅ Header avec sélecteur d'organisation
- ✅ Gestion d'erreurs et loading states
- ✅ Adaptation des composants existants pour API

**Détails techniques Phase 2.2**:
- Migration complète de localStorage vers PostgreSQL
- Authentification Auth0 pleinement fonctionnelle
- Multi-tenant avec isolation par organisation
- Middleware d'authentification et d'organisation
- CRUD complet pour critères, projets, évaluations
- Interface utilisateur adaptée pour API backend

#### 2.3 Interface Utilisateur (EXISTANTE ✅)
- ✅ Navigation professionnelle avec indicateurs
- ✅ Composants Material-UI customisés
- ✅ Design responsive mobile/desktop
- ✅ Thème personnalisé Prioritize

#### 2.4 Fonctionnalités Métier (EXISTANTE ✅)
- ✅ Gestion critères avec pondération
- ✅ Gestion projets avec descriptions
- ✅ Matrice d'évaluation interactive
- ✅ Calculs et résultats avec graphiques

### Phase 3: Features Avancées (À DÉVELOPPER)

**Agents recommandés**: `react-expert`, `postgres-expert`, `cypress-expert`

#### 3.1 Tests End-to-End
- **Agent principal**: `cypress-expert` ou `playwright-expert`
- [ ] Tests complets du workflow utilisateur
- [ ] Tests multi-tenant et isolation des données
- [ ] Tests d'authentification Auth0
- [ ] Tests de performance et charge

#### 3.2 Optimisations Performance
- **Agent principal**: `react-expert` + `webpack-expert`
- [ ] Code splitting par routes
- [ ] Lazy loading des features
- [ ] Optimisation bundle size
- [ ] Cache stratégies frontend

#### 3.3 Collaboration Multi-Utilisateurs
- **Agent principal**: `websocket-expert`
- [ ] WebSocket pour évaluations temps réel
- [ ] Système de commentaires et annotations
- [ ] Historique des modifications
- [ ] Notifications in-app

#### 3.4 Analytics & Rapports
- **Agent principal**: `pandas-expert` ou équivalent
- [ ] Dashboard analytics avec métriques
- [ ] Comparaisons temporelles de projets
- [ ] Export avancé (PDF, Excel avec graphiques)
- [ ] Templates de rapports personnalisables

### Phase 4: Production & Déploiement (À DÉVELOPPER)

**Agents recommandés**: `kubernetes-expert`, `terraform-expert`, `github-actions-expert`

#### 4.1 CI/CD Pipeline
- **Agent principal**: `github-actions-expert`
- [ ] GitHub Actions pour tests automatisés
- [ ] Build et deploy automatisé
- [ ] Tests end-to-end avec Playwright
- [ ] Rollback automatique en cas d'erreur

#### 4.2 Infrastructure
- **Agent principal**: `terraform-expert`
- [ ] Infrastructure as Code (Terraform)
- [ ] Kubernetes deployment avec Helm
- [ ] Load balancer et CDN
- [ ] Backup automatisé base de données

---

## 📊 Configuration et Environments

### Variables d'Environnement

#### Backend (.env)
```env
# Database
DATABASE_URL=postgresql://postgres:password@localhost:5432/prioritize_dev

# Auth0 Configuration (Synchronisé avec frontend)
AUTH0_DOMAIN=dev-jrosn4qe123rc7o3.us.auth0.com
AUTH0_AUDIENCE=https://api.prioritize.cogniwaves.com
AUTH0_CLIENT_ID=your_client_id_here

# Server Configuration
PORT=3001
NODE_ENV=development
ALLOWED_ORIGINS=http://localhost:5173

# Security
LOG_FORMAT=combined
```

#### Frontend (.env.local)
```env
# Auth0 Configuration (Doit correspondre au backend)
VITE_AUTH0_DOMAIN=dev-jrosn4qe123rc7o3.us.auth0.com
VITE_AUTH0_CLIENT_ID=OKwUSAprW92cV1TdkYHTZ1DjJS4R2kP6
VITE_AUTH0_AUDIENCE=https://api.prioritize.cogniwaves.com

# API Configuration
VITE_API_BASE_URL=http://localhost:3001

# Environment
VITE_APP_ENV=development
```

---

## 🗄️ Base de Données

### Schema Multi-Tenant
La base de données utilise une architecture multi-tenant avec 6 tables principales :

1. **users** - Utilisateurs avec auth0_id
2. **organizations** - Organisations (tenants) avec slug unique
3. **user_organizations** - Relation many-to-many avec rôles (admin, user, viewer)
4. **projects** - Projets à évaluer par organisation
5. **criteria** - Critères d'évaluation avec pondération
6. **evaluations** - Évaluations/scores par projet et critère

### Sécurité et Isolation
- **Row Level Security (RLS)** : Isolation complète par organisation
- **Soft Delete** : Colonne `deleted_at` sur toutes les tables
- **Rôles** : admin (CRUD complet), user (CRUD limité), viewer (lecture seule)
- **JWT Validation** : Authentification via Auth0 avec JWKS

Voir `/database/SCHEMA_DOCUMENTATION.md` pour la documentation complète.

---

## 🧪 Architecture API et Frontend

### API Backend (Node.js/Express)
```
/api/
├── /setup                     # Configuration initiale utilisateur
├── /organizations             # CRUD organisations
├── /users                     # Gestion utilisateurs
├── /projects                  # CRUD projets
├── /criteria                  # CRUD critères
├── /evaluations              # CRUD évaluations
└── /debug                    # Routes debug (dev uniquement)
```

### Frontend Architecture
```
Frontend Components:
├── AppWithAuth.jsx           # Routes et authentification
├── AppWithData.jsx          # Wrapper API data + header
├── App.jsx                  # Application logique existante
├── contexts/
│   └── OrganizationContext  # Multi-tenant context
├── hooks/
│   ├── useAuth.js          # Auth0 integration
│   └── useAppDataAPI.js    # API synchronization
└── services/
    └── api.js              # HTTP client with interceptors
```

### Data Flow
1. **Auth0** → JWT token
2. **JWT** → Backend validation + user identification
3. **Organization Context** → Multi-tenant isolation
4. **API Calls** → CRUD operations with automatic headers
5. **React State** → Real-time UI updates

---

## 🔧 Workflows de Développement

### Développer une Nouvelle Feature

#### 1. Planning et Analyse
```bash
# Utiliser general-purpose pour analyse
agent: general-purpose
task: "Analyser requirements pour feature X et créer plan détaillé"
```

#### 2. Backend (si requis)
```bash
# Controller + routes
agent: nodejs-expert
task: "Créer controller et routes pour feature X selon architecture multi-tenant"

# Schema database
agent: postgres-expert
task: "Concevoir migrations et requêtes optimisées pour feature X"
```

#### 3. Frontend
```bash
# Integration API
agent: react-expert
task: "Intégrer feature X avec useAppDataAPI et contexts existants"

# Components
agent: react-expert  
task: "Créer composants Material-UI pour feature X"
```

#### 4. Tests et Validation
```bash
# Tests backend
agent: nodejs-expert
task: "Tests unitaires et intégration pour API feature X"

# Tests frontend
agent: react-expert + jest-expert
task: "Tests composants et hooks pour feature X"
```

### Debugging Courant

#### Frontend Issues
```bash
# Console browser et React DevTools
npm run dev
# Vérifier contexts et API calls dans DevTools
```

#### Backend Issues  
```bash
# Logs server et database
cd backend && npm run dev
# Vérifier middlewares auth et organization context
```

#### Auth Issues
```bash
# Vérifier JWT dans browser storage
# Vérifier Auth0 configuration
# Tester endpoints /api/setup/status
```

---

## 🎯 Prochaines Priorités

### Court Terme (Sprint 1-2)
1. **Tests End-to-End**
   - Agent: `cypress-expert`
   - Couvrir workflow complet : Auth0 → Setup → CRUD → Évaluation

2. **Optimisations Performance**
   - Agent: `react-expert`
   - Code splitting et lazy loading

3. **Error Handling Amélioré**
   - Agent: `react-expert`
   - Gestion d'erreurs API et retry logic

### Moyen Terme (Sprint 3-6)
1. **Collaboration Temps Réel**
   - Agent: `websocket-expert`
   - WebSocket pour évaluations collaboratives

2. **Mobile Responsive**
   - Agent: `react-expert`
   - Améliorer expérience mobile

3. **Analytics Dashboard**
   - Agent: `react-expert` + `postgres-expert`
   - Métriques et insights projets

### Long Terme (6+ mois)
1. **TypeScript Migration**
   - Agent: `typescript-expert`
   - Migration progressive vers TypeScript

2. **Microservices**
   - Agent: `kubernetes-expert`
   - Découpage API en services spécialisés

3. **AI Integration**
   - Agent: `openai-api-expert`
   - Suggestions intelligentes de critères

---

## 📞 Support et Maintenance

### Health Checks
```bash
# Frontend
curl http://localhost:5173

# Backend API
curl http://localhost:3001/health

# Database
docker-compose ps postgres
```

### Logs et Monitoring
```bash
# Frontend logs
Browser DevTools → Console

# Backend logs
cd backend && npm run dev
# Surveiller middleware logs et database queries

# Database logs
docker-compose logs postgres
```

### Maintenance Régulière
```bash
# Updates dependencies
agent: nodejs-expert
task: "Audit sécurité et update dépendances avec compatibility"

# Performance review  
agent: postgres-expert
task: "Analyser performance queries et optimiser index"
```

---

## 🎉 Conclusion

**Phase 2.2 Accomplissements** :
- ✅ Synchronisation complète Frontend ↔ Backend
- ✅ Authentification Auth0 fonctionnelle
- ✅ Multi-tenant avec isolation des données
- ✅ CRUD complet via API REST
- ✅ Interface utilisateur adaptée
- ✅ Documentation complète mise à jour

**État Actuel** :
L'application Prioritize est maintenant une **SaaS multi-tenant complètement fonctionnelle** avec backend API sécurisé et frontend React moderne. Toutes les données sont persistées en PostgreSQL avec isolation par organisation.

**Prêt pour** :
- Déploiement en production
- Développement de features avancées  
- Tests end-to-end complets
- Optimisations performance
- Collaboration équipe étendue

L'architecture est solide et extensible pour tous les développements futurs ! 🚀