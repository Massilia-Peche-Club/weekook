# Guide de Déploiement Weekook

## Vue d'ensemble

Weekook utilise **3 environnements** avec un déploiement automatique via GitHub Actions.
Chaque environnement est lié à une **branche Git** et se déploie automatiquement à chaque `push`.

```
 LOCAL (dev)          DÉVELOPPEMENT           VALIDATION             PRODUCTION
 ───────────         ─────────────           ──────────             ──────────
 localhost:5173  →   dev.weekook.com    →    val.weekook.com   →   weekook.com
 localhost:3001      branche: develop        branche: staging       branche: main
                     auto-deploy ✓           auto-deploy ✓          auto-deploy + approbation ✓
```

---

## 1. Les environnements

### 1.1 Local (développement)

| Élément      | Valeur                          |
|--------------|---------------------------------|
| Frontend     | http://localhost:5173            |
| Backend API  | http://localhost:3001            |
| Base de données | weekook_DEV (sur le serveur), via **tunnel SSH** `127.0.0.1:3307` |
| Lancement    | `npm run dev` depuis la racine  |

Le frontend Vite proxifie automatiquement `/api` et `/uploads` vers le backend local (port 3001).

**Accès à la base depuis un poste local :** MySQL n'est pas destiné à être exposé sur Internet. `npm run dev` ouvre automatiquement un tunnel SSH (`npm run db:tunnel` : port local 3307 → MySQL du serveur) avec la clé SSH personnelle de chacun. Dans le `.env` local, `DATABASE_URL` pointe donc vers `@127.0.0.1:3307/weekook_DEV`. Pour un script Prisma lancé hors de `npm run dev`, ouvrir le tunnel à part : `npm run db:tunnel`.

#### Accès SSH au serveur (une clé par personne)

Le tunnel vers la base et toute intervention sur le serveur passent par SSH, avec l'utilisateur `admin`. Il n'y a **pas de mot de passe ni de clé partagée** : chacun a **sa propre clé**. Une clé SSH, ce sont deux fichiers : la clé **privée** (`id_ed25519`), qui ne quitte jamais l'ordinateur, et la clé **publique** (`id_ed25519.pub`), que l'on peut transmettre sans risque.

**1. Créer sa clé** (une fois par ordinateur), dans le Terminal (Mac) ou PowerShell (Windows) :

```bash
ssh-keygen -t ed25519 -C "<prénom>-weekook"
```

Appuyer 3 fois sur Entrée (emplacement par défaut, pas de phrase secrète, ou en saisir une si on le souhaite). Si la commande demande `Overwrite (y/n)?`, répondre `n` : une clé existe déjà, on la réutilise.

**2. Afficher la clé publique et l'envoyer** à un associé (WhatsApp, email…) — toute la ligne, qui commence par `ssh-ed25519` :

| Mac | Windows (PowerShell) |
|---|---|
| `cat ~/.ssh/id_ed25519.pub` | `type $env:USERPROFILE\.ssh\id_ed25519.pub` |

**3. L'associé l'installe sur le serveur** (ou le demande à Claude : « Ajoute cette clé SSH sur le serveur : ssh-ed25519 … ») :

```bash
ssh admin@91.99.128.31
cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.bak-$(date +%Y%m%d)   # sauvegarde
echo 'ssh-ed25519 AAAA… <prénom>-weekook' >> ~/.ssh/authorized_keys     # une ligne par clé
awk '{print $1, $NF}' ~/.ssh/authorized_keys                             # vérifier la liste
```

Le commentaire en fin de ligne (`<prénom>-weekook`) identifie le propriétaire de chaque clé : le conserver.

**4. Tester** depuis son propre ordinateur :

```bash
ssh admin@91.99.128.31 'echo ok'
```

À la première connexion, SSH affiche l'empreinte du serveur et demande `Are you sure you want to continue connecting (yes/no)?` : répondre `yes`. La commande doit afficher `ok`. Ensuite, `npm run dev` ouvre le tunnel tout seul.

**Retirer un accès** (ordinateur perdu, départ d'un associé) : supprimer la ligne correspondante dans `~/.ssh/authorized_keys` sur le serveur (repérée par son commentaire), après sauvegarde. En cas de perte d'ordinateur, prévenir immédiatement les autres.

**Problèmes fréquents :**

| Message | Cause | Solution |
|---|---|---|
| `Permission denied (publickey)` | Clé pas (encore) installée sur le serveur, ou autre clé utilisée | Vérifier avec un associé que la ligne `<prénom>-weekook` figure dans `authorized_keys` ; renvoyer la clé publique |
| `Connection timed out` | Réseau qui bloque le port 22 (Wi-Fi d'entreprise, hôtel…) | Essayer depuis un autre réseau (partage de connexion du téléphone) |
| `bind [127.0.0.1]:3307: Address already in use` | Un tunnel est déjà ouvert (autre terminal) | Fermer l'autre `npm run dev` / `npm run db:tunnel`, ou le réutiliser |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | L'empreinte du serveur a changé | **Ne pas forcer** : prévenir les associés avant toute action |

### 1.2 DEV (dev.weekook.com)

| Élément      | Valeur                          |
|--------------|---------------------------------|
| URL          | https://dev.weekook.com         |
| Branche Git  | `develop`                       |
| Serveur      | 91.99.128.31 (Hetzner)         |
| Répertoire   | `/var/www/weekook-dev/`         |
| Base de données | `weekook_DEV`               |
| Port backend | 3001                            |
| Process PM2  | `weekook-dev`                   |
| Workflow     | `.github/workflows/deploy-dev.yml` |

### 1.3 VAL (val.weekook.com)

| Élément      | Valeur                          |
|--------------|---------------------------------|
| URL          | https://val.weekook.com         |
| Branche Git  | `staging`                       |
| Serveur      | 91.99.128.31 (Hetzner)         |
| Répertoire   | `/var/www/weekook-val/`         |
| Base de données | `weekook_VAL`               |
| Port backend | 3002                            |
| Process PM2  | `weekook-val`                   |
| Workflow     | `.github/workflows/deploy-val.yml` |

### 1.4 PROD (weekook.com)

| Élément      | Valeur                          |
|--------------|---------------------------------|
| URL          | https://weekook.com             |
| Branche Git  | `main`                          |
| Serveur      | 91.99.128.31 (Hetzner)         |
| Répertoire   | `/var/www/weekook-prod/`        |
| Base de données | `weekook_PRD`               |
| Port backend | 3003                            |
| Process PM2  | `weekook-prod`                  |
| Workflow     | `.github/workflows/deploy-prod.yml` |
| Particularité | **Approbation manuelle requise** via GitHub Environment `production` |

---

## 2. Le workflow Git

### 2.1 Branches

```
fix/<N>-…, feat/…  ← une branche par issue / sujet
   ↓ pull request (obligatoire : develop est protégée)
develop    ← intégration, auto-deploy sur dev.weekook.com
   ↓ merge
staging    ← validation client/métier, auto-deploy sur val.weekook.com
   ↓ merge
main       ← production, auto-deploy + approbation manuelle sur weekook.com
```

### 2.2 Flux de travail quotidien

**Développer une fonctionnalité :**

`develop` est protégée (règle GitHub « develop : pull request obligatoire ») : **aucun push direct**, pas de force-push, pas de suppression. Tout passe par une pull request.

```bash
# 1. Partir de develop à jour, créer une branche par issue
git checkout develop && git pull
git checkout -b fix/86-prix-forfait        # ou feat/…, docs/…, chore/…

# 2. Coder, tester en local
npm run dev

# 3. Committer, pousser la branche, ouvrir et fusionner la pull request
git add <fichiers>
git commit -m "fix(#86): description courte"
git push -u origin fix/86-prix-forfait
gh pr create --base develop --title "fix(#86): …" --body "Corrige #86 …"
gh pr merge --squash --delete-branch
# → la fusion met à jour develop → GitHub Actions déploie sur dev.weekook.com (≈30s)
```

Procédure complète (réservation de l'issue, statut « In review ») : `CLAUDE.md` à la racine du dépôt.

**Promouvoir en validation :**

```bash
# 1. Se placer sur staging
git checkout staging

# 2. Merger develop dans staging
git merge develop

# 3. Pousser
git push origin staging
# → GitHub Actions déploie automatiquement sur val.weekook.com (≈30s)
```

**Promouvoir en production :**

```bash
git checkout main
git merge staging
git push origin main
# → GitHub Actions crée un run en attente d'approbation
# → Aller sur GitHub → Actions → Cliquer "Review deployments" → Approuver
# → Le déploiement s'exécute sur weekook.com
```

### 2.3 Résumé en une commande

```bash
# Déployer sur DEV (depuis une branche, via pull request) :
git push -u origin <branche> && gh pr create --base develop --fill && gh pr merge --squash --delete-branch

# Déployer sur VAL :
git checkout staging && git merge develop && git push origin staging

# Déployer sur PROD (nécessite approbation dans GitHub Actions) :
git checkout main && git merge staging && git push origin main
```

---

## 3. GitHub Actions — Comment ça marche

### 3.1 Principe

Chaque environnement a un fichier workflow dans `.github/workflows/` :

| Fichier                    | Déclenché par              | Déploie sur          |
|---------------------------|----------------------------|----------------------|
| `deploy-dev.yml`          | Push sur `develop`         | dev.weekook.com      |
| `deploy-val.yml`          | Push sur `staging`         | val.weekook.com      |
| `deploy-prod.yml`         | Push sur `main` + approbation | weekook.com       |

### 3.2 Ce que fait un déploiement

Quand on pousse sur une branche, GitHub Actions exécute ces étapes **sur le serveur via SSH** :

```
1. git pull origin <branche>         ← Récupère le dernier code
2. npm install --workspaces          ← Installe/met à jour les dépendances
3. npx prisma generate               ← Régénère le client Prisma
4. npx prisma db push --accept-data-loss ← Applique les changements de schéma
5. npm run build                      ← Build client (Vite) + server (TypeScript)
6. pm2 reload <process>              ← Redémarre le backend sans downtime
```

**Tâches automatiques au démarrage du backend** (à chaque `pm2 reload`, sur tous les environnements) :

| Tâche | Rôle |
|-------|------|
| `seedConfig()` | Crée les valeurs de configuration par défaut manquantes (n'écrase jamais l'existant) |
| `normalizeKookerSpecialties()` | Convertit en listes JSON les spécialités kooker stockées en texte |
| `backfillKookerCoordinates()` | En arrière-plan : géolocalise les kookers qui ont une ville mais pas de coordonnées |

Ces tâches sont idempotentes : elles ne font rien si les données sont déjà à jour.

**Accès réseau sortant requis** : le serveur appelle `https://geo.api.gouv.fr` et `https://data.geopf.fr` (localisation des adresses des kookers et de l'adresse de recherche des clients, autocomplétion). Si ces API sont injoignables, l'autocomplétion et la recherche par adresse échouent (message « adresse introuvable »), mais le reste du site fonctionne. Délai de 8 s avec une nouvelle tentative.

### 3.3 Secrets GitHub

Les workflows utilisent des secrets configurés dans **GitHub → Settings → Secrets** :

| Secret            | Description                    | Valeur                  |
|-------------------|--------------------------------|-------------------------|
| `SSH_HOST`        | IP du serveur                  | 91.99.128.31            |
| `SSH_USER`        | Utilisateur SSH                | admin                   |
| `SSH_PRIVATE_KEY` | Clé privée SSH (RSA/Ed25519)   | Contenu de la clé privée |

Ces secrets sont **partagés** entre tous les workflows (même serveur).

### 3.4 Vérifier un déploiement

1. Aller sur **GitHub → Actions** : https://github.com/guillaumeroca/weekook/actions
2. Cliquer sur le dernier run pour voir les logs
3. Icône verte ✓ = succès, rouge ✗ = échec

En cas d'échec, cliquer sur le job pour voir l'erreur dans les logs.

---

## 4. Architecture serveur

### 4.1 Vue d'ensemble

```
┌──────────────────────────────────────────────────────────┐
│                   Serveur Hetzner                        │
│                   91.99.128.31                           │
│                   Ubuntu 24.04                           │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                    NGINX                             │ │
│  │         (reverse proxy + SSL + static)               │ │
│  │                                                      │ │
│  │  dev.weekook.com ──→ :3001 + /var/www/weekook-dev/  │ │
│  │  val.weekook.com ──→ :3002 + /var/www/weekook-val/  │ │
│  │  weekook.com     ──→ :3003 + /var/www/weekook-prod/ │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                          │
│  ┌───────────────┐  ┌───────────────┐  ┌──────────────┐ │
│  │  PM2          │  │  PM2          │  │  PM2         │ │
│  │  weekook-dev  │  │  weekook-val  │  │  weekook-prod│ │
│  │  port 3001    │  │  port 3002    │  │  port 3003   │ │
│  └───────┬───────┘  └───────┬───────┘  └──────┬───────┘ │
│          │                  │                  │          │
│  ┌───────┴──────────────────┴──────────────────┴───────┐ │
│  │                    MySQL 8                           │ │
│  │                    port 3306                         │ │
│  │                                                      │ │
│  │  weekook_DEV    weekook_VAL    weekook_PRD          │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

### 4.2 Nginx

Chaque environnement a sa config Nginx :

```
/etc/nginx/sites-available/weekook-dev    → dev.weekook.com
/etc/nginx/sites-available/weekook-val    → val.weekook.com
/etc/nginx/sites-available/weekook.com    → weekook.com (+ www redirect)
```

Nginx gère :
- **SSL** (certificats Let's Encrypt via Certbot, renouvellement auto)
- **Static files** : sert le frontend buildé (`client/dist/`)
- **Reverse proxy** : redirige `/api/` et `/uploads/` vers le backend Node.js
- **SPA fallback** : renvoie `index.html` pour toutes les routes frontend
- **IP réelle du visiteur** : les blocs `location /api` transmettent `X-Real-IP` et `X-Forwarded-For`. Le backend est configuré avec `app.set('trust proxy', 1)` : sans ces en-têtes, tous les visiteurs auraient l'IP de Nginx et partageraient les mêmes limites de requêtes (connexion, mot de passe oublié, contact)

### 4.3 PM2

PM2 gère les processus Node.js backend :

```bash
# Voir l'état de tous les processus
pm2 status

# Logs d'un processus
pm2 logs weekook-dev
pm2 logs weekook-val
pm2 logs weekook-prod

# Redémarrer manuellement
pm2 reload weekook-dev
pm2 reload weekook-val
pm2 reload weekook-prod

# Sauvegarder la config PM2 (persist au reboot)
pm2 save
```

### 4.4 Fichiers .env serveur

Chaque environnement a son propre `.env` (jamais committé) :

```
/var/www/weekook-dev/.env    → config DEV
/var/www/weekook-val/.env    → config VAL
/var/www/weekook-prod/.env   → config PROD
```

Variables clés qui changent entre environnements :

| Variable         | DEV                              | VAL                              | PROD                             |
|-----------------|----------------------------------|----------------------------------|----------------------------------|
| DATABASE_URL    | mysql://...@localhost/weekook_DEV | mysql://...@localhost/weekook_VAL | mysql://...@localhost/weekook_PRD |
| PORT            | 3001                             | 3002                             | 3003                             |
| CORS_ORIGIN     | https://dev.weekook.com          | https://val.weekook.com          | https://weekook.com              |
| COOKIE_DOMAIN   | dev.weekook.com                  | val.weekook.com                  | weekook.com                      |
| APP_URL         | https://dev.weekook.com          | https://val.weekook.com          | https://weekook.com              |
| JWT_SECRET      | (secret unique DEV)              | (secret unique VAL)              | (secret unique PROD)             |

---

### 4.5 DNS du domaine et emails

Le domaine `weekook.com` est **enregistré chez Hetzner**, et son DNS est géré par les serveurs Hetzner (`ns1.your-server.de`, `ns3.second-ns.de`, `ns.second-ns.com`).

**Où modifier le DNS :** konsoleH → *Services* → *DNS Administration* → **Edit**. Le bouton ouvre la **Hetzner Console** (console.hetzner.com → DNS → weekook.com), où se trouve l'éditeur d'enregistrements. Ne jamais cliquer sur *Delete* ni sur *Reset* dans le bloc « Zone File » de konsoleH.

**Enregistrements en place (novembre 2026) :**

| Type | Nom | Valeur | Rôle |
|------|-----|--------|------|
| A | `@`, `www`, `dev`, `val`, `formation`, `smashlyai` | `91.99.128.31` | Sites hébergés sur le VPS |
| MX | `@` | `10 mx1.improvmx.com.` · `20 mx2.improvmx.com.` | **Réception** des emails @weekook.com (ImprovMX) |
| TXT | `@` | `v=spf1 include:spf.improvmx.com ~all` | SPF de la réception (ImprovMX) |
| MX | `send` | `10 feedback-smtp.eu-west-1.amazonses.com.` | **Envoi** des emails du site (Resend) |
| TXT | `send` | `v=spf1 include:amazonses.com ~all` | SPF de l'envoi (Resend) |
| TXT | `resend._domainkey` | clé DKIM | Signature des emails envoyés (Resend) |
| TXT | `_dmarc` | `v=DMARC1; p=none;` | Politique DMARC (mode observation) |
| TXT | `_acme-challenge` | jeton | Certificat SSL (Let's Encrypt) |

**Emails du domaine — deux circuits indépendants :**
- **Envoi** (notifications du site, `notifications@weekook.com`) : **Resend**, clé `RESEND_API_KEY` dans le `.env`. Enregistrements `send.*`, `resend._domainkey`.
- **Réception** : redirection **ImprovMX** (offre gratuite, compte au nom de Guillaume) :
  - `contact@weekook.com` → boîtes perso des 3 associés (Guillaume, Pierre, Wil) — liste exacte dans l'alias `contact` sur app.improvmx.com
  - attrape-tout `*@weekook.com` → boîte de Guillaume (créé automatiquement par ImprovMX)
  - Limites de l'offre gratuite : 500 emails reçus par jour, 5 destinataires maximum par alias, **aucun envoi** (on répond depuis sa boîte perso)
  - Les alias se gèrent sur app.improvmx.com. L'onglet *DNS Records* du domaine vérifie que les MX et le SPF sont en place.

> ⚠️ Modifier les enregistrements de **réception** (MX/TXT `@`) ne doit jamais toucher ceux d'**envoi** (`send.*`, `resend._domainkey`), et inversement. Si un autre service d'envoi est ajouté un jour, son SPF doit être **fusionné** dans l'unique TXT `v=spf1` de la racine.

---

## 5. Opérations courantes

### 5.1 Déployer une correction urgente

```bash
# Fix sur une branche, fusionnée dans develop
git checkout develop && git pull && git checkout -b fix/<N>-urgent
# ... faire le fix ...
git add <fichiers> && git commit -m "fix(#N): description"
git push -u origin fix/<N>-urgent && gh pr create --base develop --fill && gh pr merge --squash --delete-branch
# → DEV mis à jour

# Propager immédiatement en VAL
git checkout staging && git merge develop && git push origin staging
# → VAL mis à jour

# Propager en PROD (si validé en VAL)
git checkout main && git merge staging && git push origin main
# → Approuver dans GitHub Actions → PROD mis à jour
```

### 5.2 Vérifier l'état du serveur

```bash
ssh admin@91.99.128.31

# État des processus
pm2 status

# Logs en temps réel
pm2 logs weekook-dev --lines 50
pm2 logs weekook-val --lines 50

# Vérifier Nginx
sudo nginx -t
sudo systemctl status nginx

# Vérifier les certificats SSL
sudo certbot certificates
```

### 5.3 Rollback (retour arrière)

```bash
# Sur le serveur, revenir au commit précédent
ssh admin@91.99.128.31
cd /var/www/weekook-dev   # ou weekook-val
git log --oneline -5      # voir les derniers commits
git checkout <commit-hash>
npm run build
pm2 reload weekook-dev
```

Puis corriger le code en local et re-pousser.

### 5.4 Modifier le schéma de base de données

```bash
# 1. Modifier prisma/schema.prisma en local
# 2. Tester en local
npx prisma db push

# 3. Fusionner dans develop (pull request) → le workflow exécute automatiquement prisma db push
#    ⚠️ base dev partagée : prévenir les autres associés avant
git add prisma/schema.prisma && git commit -m "schema: description"
git push -u origin <branche> && gh pr create --base develop --fill && gh pr merge --squash --delete-branch
```

**Attention** : `prisma db push --accept-data-loss` dans les workflows peut supprimer des colonnes. Pour la production, utiliser `prisma migrate` à la place.

### 5.5 Ajouter une variable d'environnement

1. Se connecter en SSH : `ssh admin@91.99.128.31`
2. Éditer le `.env` de l'environnement : `nano /var/www/weekook-dev/.env`
3. Redémarrer le processus : `pm2 reload weekook-dev`

### 5.6 Consulter les logs d'un déploiement GitHub Actions

1. Aller sur https://github.com/guillaumeroca/weekook/actions
2. Cliquer sur le workflow run concerné
3. Cliquer sur le job `deploy`
4. Lire les logs étape par étape

---

## 6. Dépannage

### Le déploiement GitHub Actions échoue

| Symptôme | Cause probable | Solution |
|----------|---------------|----------|
| `Permission denied (publickey)` | Clé SSH invalide | Vérifier le secret `SSH_PRIVATE_KEY` dans GitHub |
| `npm install` échoue | Dépendance cassée | Se connecter en SSH et lancer manuellement |
| `prisma db push` échoue | Conflit de schéma | Se connecter en SSH et résoudre manuellement |
| `pm2 reload` échoue | Process inexistant | Se connecter en SSH et `pm2 start` |
| `git pull` échoue | Conflits locaux | Se connecter en SSH et `git reset --hard origin/<branche>` |

### Le site ne répond pas

```bash
ssh admin@91.99.128.31

# 1. Vérifier PM2
pm2 status
# Si le process est "errored" :
pm2 logs weekook-dev --lines 100

# 2. Vérifier Nginx
sudo systemctl status nginx
sudo nginx -t

# 3. Vérifier le port
curl http://localhost:3001/api/v1/auth/me   # DEV
curl http://localhost:3002/api/v1/auth/me   # VAL
curl http://localhost:3003/api/v1/auth/me   # PROD
```

### Problème de certificat SSL

```bash
# Renouveler manuellement
sudo certbot renew

# Vérifier l'expiration
sudo certbot certificates
```

---

## 7. Checklist — Ajouter un nouvel environnement

Pour référence, voici les étapes pour créer un nouvel environnement (ex: PROD) :

1. **DNS** : Ajouter un enregistrement A `weekook.com → 91.99.128.31` dans la Hetzner Console (voir §4.5), sans toucher aux enregistrements MX/TXT des emails
2. **MySQL** : Créer la base `weekook_PRD` et son utilisateur
3. **Clone** : `git clone` dans `/var/www/weekook-prod/`, checkout `main`
4. **.env** : Créer le fichier avec les variables de l'environnement
5. **Build** : `npm install && npx prisma generate && npx prisma db push && npm run build`
6. **PM2** : `pm2 start server/dist/app.js --name weekook-prod && pm2 save`
7. **Nginx** : Créer la config dans `/etc/nginx/sites-available/`, activer, reload
8. **SSL** : `sudo certbot --nginx -d weekook.com`
9. **GitHub Actions** : Créer `.github/workflows/deploy-prod.yml` sur la branche `main`
10. **Tester** : Ouvrir le site et vérifier
