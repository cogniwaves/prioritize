# 🎯 Prioritize - SaaS Multi-Tenant de Priorisation de Projets

**Version 2.2** | Application complète avec synchronisation Frontend-Backend ✅

## 🚀 Vue d'Ensemble

Prioritize est une application SaaS moderne de priorisation de projets utilisant une matrice d'évaluation interactive. L'application permet aux organisations d'évaluer et de prioriser leurs projets selon des critères personnalisés avec une interface intuitive et des calculs automatisés.

### ✨ Fonctionnalités Principales

- **🏢 Multi-tenant** : Isolation complète des données par organisation
- **🔐 Authentification Auth0** : Connexion sécurisée avec JWT
- **📊 Matrice d'évaluation** : Interface interactive pour évaluer les projets
- **⚖️ Critères pondérés** : Système de critères avec importance variable
- **📈 Calculs automatiques** : Scores et classements en temps réel
- **👥 Gestion multi-utilisateurs** : Rôles admin, user, viewer
- **💾 Persistance PostgreSQL** : Base de données sécurisée avec RLS
- **📱 Interface responsive** : Design adaptatif Material-UI

## 🏗️ Architecture

### Stack Technique
- **Frontend** : React 19 + Vite + Material-UI
- **Backend** : Node.js + Express.js + PostgreSQL
- **Auth** : Auth0 avec JWT/JWKS
- **Database** : PostgreSQL avec Row Level Security
- **Deploy** : Docker Compose pour développement

### Structure du Projet
```
/home/poiqwepoi/PROJETS/prioritize/
├── src/                       # Frontend React
├── backend/                   # API Node.js/Express  
├── database/                  # Documentation schéma DB
├── docs/                      # Documentation complète
├── package.json               # Frontend dependencies
├── docker-compose.yml         # Infrastructure PostgreSQL
├── CLAUDE.md                  # Guide complet développement
└── prioritize/                # [Historique - ne pas modifier]
```

## 🚀 Installation et Démarrage

### Prérequis
- Node.js 18+
- Docker et Docker Compose
- Git

### Installation Rapide
```bash
# 1. Cloner et installer
cd /home/poiqwepoi/PROJETS/prioritize
npm install
cd backend && npm install && cd ..

# 2. Démarrer PostgreSQL
docker-compose up -d

# 3. Configurer Auth0 (voir section Configuration)

# 4. Démarrer les services
npm run dev          # Frontend (port 5173)
cd backend && npm run dev    # Backend (port 3001)
```

### Configuration Auth0

#### Backend (.env)
```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/prioritize_dev
AUTH0_DOMAIN=your-auth0-domain.auth0.com
AUTH0_AUDIENCE=your-api-audience
PORT=3001
NODE_ENV=development
```

#### Frontend (.env.local)
```env
VITE_AUTH0_DOMAIN=your-auth0-domain.auth0.com
VITE_AUTH0_CLIENT_ID=your-auth0-client-id
VITE_AUTH0_AUDIENCE=your-api-audience
VITE_API_BASE_URL=http://localhost:3001
```

## 📖 Utilisation

### Premier Démarrage
1. **Créer compte Auth0** → L'application vous redirige vers Auth0
2. **Configuration initiale** → Créer votre organisation et profil
3. **Ajouter critères** → Définir vos critères d'évaluation avec pondération
4. **Créer projets** → Ajouter les projets à évaluer
5. **Évaluer** → Attribuer des scores selon vos critères
6. **Analyser** → Consulter les résultats et classements

### Fonctionnalités Avancées
- **Multi-utilisateurs** : Inviter des collaborateurs avec rôles
- **Export** : Télécharger résultats en JSON
- **Gestion organisations** : Créer/gérer plusieurs organisations
- **Historique** : Suivi des modifications et évaluations

## 🧪 Tests et Développement

### Tests
```bash
# Tests frontend
npm test

# Tests backend  
cd backend && npm test

# Linting
npm run lint
```

### Base de Données
```bash
# Accès direct PostgreSQL
docker exec -it prioritize-postgres-1 psql -U postgres -d prioritize_dev

# Reset données développement
curl -X DELETE http://localhost:3001/api/debug/reset-all-organizations
```

## 📚 Documentation

- **[CLAUDE.md](./CLAUDE.md)** - Guide complet développement avec agents Claude
- **[Schema DB](./database/SCHEMA_DOCUMENTATION.md)** - Documentation base de données
- **[API Docs](./docs/API_DOCUMENTATION.md)** - Documentation API complète

## 🗄️ Base de Données

### Schema Multi-Tenant
- **users** - Utilisateurs avec authentification Auth0
- **organizations** - Organisations (tenants) isolées  
- **user_organizations** - Rôles utilisateurs par organisation
- **projects** - Projets à évaluer
- **criteria** - Critères d'évaluation pondérés
- **evaluations** - Scores par projet/critère

### Sécurité
- **Row Level Security (RLS)** : Isolation complète par organisation
- **JWT Validation** : Authentification sécurisée Auth0
- **Rôles granulaires** : admin, user, viewer avec permissions différenciées

## 🔄 Phases de Développement

### ✅ Phase 1 : Backend API (Terminée)
- API REST complète (24 endpoints)
- Authentification Auth0 avec JWT
- Base de données PostgreSQL multi-tenant
- Tests et documentation

### ✅ Phase 2.1 : Auth0 Frontend (Terminée)  
- Intégration Auth0 React SDK
- Routes protégées et onboarding
- Context multi-organisation

### ✅ Phase 2.2 : Frontend-Backend Sync (Terminée)
- Remplacement localStorage par API PostgreSQL
- Synchronisation temps réel Frontend ↔ Backend
- CRUD complet via API REST
- Interface adaptée pour données persistantes

### 🔄 Phase 3 : Features Avancées (Planifiée)
- Tests end-to-end complets
- Collaboration temps réel (WebSocket)
- Analytics et rapports avancés
- Optimisations performance

## 🤝 Développement Collaboratif

### Agents Claude Recommandés
- `react-expert` - Frontend et interface utilisateur
- `nodejs-expert` - Backend API et optimisations
- `postgres-expert` - Base de données et performance
- `jwt-expert` - Sécurité et authentification
- `cypress-expert` - Tests end-to-end

### Workflow Git
```bash
# Feature branches
git checkout -b feature/nouvelle-fonctionnalite
git commit -m "feat: ajouter nouvelle fonctionnalité"
git push origin feature/nouvelle-fonctionnalite
```

## 📊 État du Projet

### Métriques Actuelles
- **Endpoints API** : 24 (CRUD complet)
- **Tables DB** : 6 (schema optimisé)
- **Components React** : 15+ (architecture modulaire)
- **Auth Integration** : Auth0 complet
- **Multi-tenant** : Isolation complète

### Statut Fonctionnel
- ✅ Authentification et onboarding
- ✅ Gestion critères avec pondération
- ✅ Gestion projets avec descriptions
- ✅ Matrice d'évaluation interactive
- ✅ Calculs et résultats automatiques
- ✅ Export données JSON
- ✅ Interface responsive

## 🚀 Prochaines Étapes

1. **Tests E2E** - Couverture complète workflow utilisateur
2. **Performance** - Optimisations bundle et requêtes
3. **Collaboration** - Features multi-utilisateurs temps réel
4. **Analytics** - Dashboard métriques avancées
5. **Mobile** - Application mobile native/PWA

## 📞 Support

### Debugging
- **Frontend** : Browser DevTools + React DevTools
- **Backend** : Logs console + endpoint `/api/health`
- **Database** : `docker-compose logs postgres`

### Issues Connues
Aucune issue majeure connue. L'application est stable et prête pour production.

## 📄 Licence

Projet privé - Tous droits réservés

---

**Prioritize v2.2** - Une application SaaS moderne et complète pour la priorisation de projets ! 🎯