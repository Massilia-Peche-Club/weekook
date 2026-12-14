# Documentation Weekook V2

Documentation technique du projet Weekook — plateforme de cuisine à domicile.

## Index

| Document | Description |
|----------|-------------|
| [NOTICE_EQUIPE.md](./NOTICE_EQUIPE.md) | **Notice d'utilisation pour les associés** — travailler avec Claude, issues, validation, règles d'or |
| [SPECS_FONCTIONNELLES.md](./SPECS_FONCTIONNELLES.md) | Spécifications fonctionnelles — parcours utilisateur, règles métier, 75+ scénarios de test |
| [SPECS.md](./SPECS.md) | Spécifications techniques — schéma DB, endpoints API, validations Zod, logique serveur |
| [DOCUMENTATION_WEEKOOK.md](./DOCUMENTATION_WEEKOOK.md) | Fonctionnalités & règles de gestion — vue d'ensemble du produit |
| [ADMIN_GUIDE.md](./ADMIN_GUIDE.md) | Guide utilisateur du backoffice administrateur |
| [GUIDE_DEPLOIEMENT.md](./GUIDE_DEPLOIEMENT.md) | Guide de déploiement en production |
| [GUIDE_PAIEMENTS_STRIPE.md](./GUIDE_PAIEMENTS_STRIPE.md) | Guide d'utilisation des paiements Stripe Connect |

## Architecture résumée

- **Client** : React 18 + TypeScript + Vite 6 + Tailwind CSS 4
- **Server** : Express.js + Prisma ORM + MySQL
- **Auth** : JWT httpOnly cookies, bcrypt 12 rounds
- **Email** : envoi par Resend (`notifications@weekook.com`) ; réception de `contact@weekook.com` par redirection ImprovMX vers les associés (voir GUIDE_DEPLOIEMENT §4.5)
- **Géolocalisation** : API publiques geo.api.gouv.fr et Base Adresse Nationale — le serveur localise les adresses (clients et kookers) ; recherche à l'adresse de la prestation selon la zone d'intervention des kookers

## Démarrage rapide

```bash
# Backend
cd server && npm run dev     # → http://localhost:3001

# Frontend
cd client && npx vite        # → http://localhost:5173
```
