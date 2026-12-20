# Weekook — instructions pour Claude Code (équipe)

Ce fichier est lu automatiquement par Claude Code chez chacun des 3 associés (Guillaume, Pierre, Wil).
Il est **public** (dépôt GitHub public) : **jamais** de mot de passe, clé, token, adresse email perso ou donnée client ici.
Les secrets sont dans le coffre **Proton Pass « Weekook »** (voir § Secrets).

## Règles générales
- Répondre en **français**.
- Identifiants affichés (réservations, prestations, utilisateurs…) : **toujours sur 5 chiffres** (`#00042`).
- Faire ce qui est demandé, rien de plus ; ne pas créer de fichiers ni de fonctionnalités non demandés.
- Ne jamais lire ni afficher le contenu d'un `.env` ; ne jamais committer de secret.
- Avant de modifier les **données** de la base dev (scripts, backfills, corrections) ou son **schéma** : prévenir les deux autres associés (la base dev est commune).

## Projet
Plateforme de cuisine à domicile : des kookers proposent des repas (**KOOK**) et des cours (**COURS**, affiché « KOURS »).
- **Monorepo** npm workspaces : `client/` (React 18 + TypeScript + Vite 6 + Tailwind 4 + Shadcn/Radix), `server/` (Express + Prisma + MySQL), `shared/`
- **Auth** : JWT en cookie httpOnly (SameSite strict), bcrypt 12 rounds ; `req.user.userId` / `req.user.role` après `authenticate`
- **Paiements** : Stripe Connect (comptes Express, capture manuelle) ; **emails** : Resend
- **Documentation** (à tenir à jour à chaque évolution) : `docs/` — `SPECS_FONCTIONNELLES.md` (règles + scénarios de recette), `SPECS.md` (technique, **85 endpoints**, schéma), `DOCUMENTATION_WEEKOOK.md`, `ADMIN_GUIDE.md`, `GUIDE_DEPLOIEMENT.md`, `GUIDE_PAIEMENTS_STRIPE.md`. Régénérer les PDF après modification : `cd docs && npx --yes md-to-pdf <fichiers.md> < /dev/null`

## Environnements
| Env | URL | Branche | Déploiement |
|---|---|---|---|
| Local | localhost:5173 (front) / :3001 (API) | — | `npm run dev` (racine) |
| Dev | dev.weekook.com | `develop` | **auto** (GitHub Actions) à chaque fusion dans `develop` |
| Val | val.weekook.com | `staging` | auto |
| Prod | weekook.com | `main` | auto, avec approbation (pas encore ouvert) |

- Serveur : VPS Hetzner `91.99.128.31` (Ubuntu 24.04, Nginx, PM2 `weekook-dev`, MySQL), **partagé avec d'autres projets** : ne toucher qu'aux éléments weekook.
- Le déploiement exécute `prisma db push --accept-data-loss` : un changement de schéma s'applique à la base de l'environnement.
- Base locale = **base dev distante** (`weekook_DEV`), atteinte par **tunnel SSH** : `npm run dev` lance `npm run db:tunnel` (127.0.0.1:3307 → MySQL du serveur). Le `.env` local a `DATABASE_URL=…@127.0.0.1:3307/weekook_DEV`. Pour un script Prisma hors `npm run dev` : lancer `npm run db:tunnel` à part.
- Proxy Vite : `/api` et `/uploads` → localhost:3001 ; `server/tsconfig.json` en CommonJS (sinon `__dirname` plante).

## Conventions techniques
- Prix en **centimes** en base (÷100 à l'affichage) ; durées en **minutes**.
- Réponses API : `{ success: true, data }` ou `{ success: false, error }`.
- Champs JSON (`type`, `specialties`, `allergens`…) : **listes JSON natives** — jamais `JSON.stringify` avant Prisma (filtres `array_contains`).
- Une prestation a **exactement un type** (`["KOOK"]` ou `["COURS"]`) ; la modification d'offre ne permet pas le double type.
- Spécialités : uniquement la liste admin `configs.specialties` (`SpecialtyPicker` client, `assertAllowedSpecialties` serveur).
- Durée : désactivée pour les KOOK (0 en base), affichée seulement pour les COURS (`hasDuration`).
- Prix d'une réservation : `server/src/lib/pricing.ts` — forfait = `minGuests` de l'offre, sinon config `kookBaseGuests` (6) ; même règle côté écran.
- Kooker : `serviceRadiusKm` (zone autour de son adresse) ; `latitude`/`longitude` **internes**, calculés par le serveur, jamais saisis ni renvoyés.
- Recherche : à l'adresse de la prestation (« Chez moi » par défaut ou autre adresse) ; un kooker ressort si l'adresse est dans sa zone ; aucune distance affichée.
- Rate limiting : compteur **par route et par IP** ; `app.set('trust proxy', 1)` (IP réelle derrière Nginx).
- Design : primary `#c1a0fd` (hover `#b090ed`), fond `#f2f4fc`, texte `#111125`, Inter, `rounded-[20px]` cartes / `rounded-[12px]` boutons, padding `px-4 md:px-8 lg:px-[96px]`.

## Emails et DNS
- **Envoi** (notifications du site, `notifications@weekook.com`) : Resend (`RESEND_API_KEY`). Contrôler `{ error }` de `resend.emails.send` (pas d'exception en cas de refus).
- **Réception** : redirection ImprovMX (gratuite) — `contact@weekook.com` → boîtes perso des 3 associés ; attrape-tout `*@weekook.com` → Guillaume. Gestion sur app.improvmx.com (compte de Guillaume).
- **DNS** weekook.com : Hetzner Console (konsoleH → Services → DNS Administration → Edit). Ne jamais toucher aux enregistrements Resend (`send.*`, `resend._domainkey`). Détail : `docs/GUIDE_DEPLOIEMENT.md` §4.5.

## Organisation à trois

### Comptes
- Chacun a **son propre** compte Claude (Pro) et **son propre** compte GitHub, membre de l'organisation `Massilia-Peche-Club`. Pas de compte partagé.
- Chacun a **sa propre clé SSH** sur le serveur (voir § Arrivée d'un associé).

### Secrets — coffre Proton Pass « Weekook »
Coffre partagé (offre gratuite : propriétaire + 2 invités), propriétaire : Guillaume. Contenu attendu :
| Élément | Contenu |
|---|---|
| `.env` local (dev) | Note sécurisée = contenu complet du `.env` à la racine de `DEV/` |
| Base dev MySQL | utilisateur `weekook_dev_user`, mot de passe |
| Serveur Hetzner (SSH) | hôte, utilisateur ; chacun utilise **sa** clé SSH (pas de clé partagée) |
| Hetzner (konsoleH / Console) | identifiant du compte, mot de passe, 2FA |
| GitHub | rien (comptes personnels) ; secrets CI dans *Settings → Secrets* du dépôt |
| Stripe | accès dashboard (mode test), clés `sk_test`/`pk_test`, `whsec` |
| Resend | accès dashboard, `RESEND_API_KEY` |
| ImprovMX | identifiant du compte (alias `contact`) |
| Comptes admin de test du site | emails / mots de passe des comptes de recette |
Règle : un secret qui change est mis à jour **d'abord** dans le coffre, puis dans les `.env` concernés.

### Toute modification passe par une issue
Règle : **toute pull request correspond à une issue**, y compris les évolutions demandées directement à Claude (« ajoute un filtre… »).
- Si l'associé demande une évolution **sans numéro d'issue** : chercher d'abord une issue ouverte qui couvre déjà le sujet (`gh issue list --state open --search "<mots-clés>"`). S'il n'y en a pas, **la créer** puis la réserver (étape 2 ci-dessous) avant d'écrire du code :
  ```bash
  gh issue create --title "<titre court>" --body "<besoin en 2-3 lignes, du point de vue de l'utilisateur>" --label <enhancement|bug|technique|documentation>
  gh project item-add 1 --owner Massilia-Peche-Club --url <url de l'issue>
  ```
  Étiquettes : `bug` (anomalie), `enhancement` (évolution visible), `technique` (sécurité, performances, réorganisation du code), `documentation`.
- **Exception — pas d'issue** pour une faute de frappe, une mise à jour de dépendance, une petite correction de doc ou de configuration sans effet visible : pull request seule, titre `chore: …` ou `docs: …`. Critère : *si un associé doit vérifier quelque chose sur le site, il faut une issue.*
- Les sujets de **sécurité sensibles** (failles, accès) ne vont **pas** dans une issue (publique) mais dans la note « Sécurité — points ouverts » du coffre.

Notice d'utilisation pour les associés : `docs/NOTICE_EQUIPE.md`.

### Travail sur les issues — une branche par issue
1. **Lire** les issues ouvertes et leurs **nouveaux commentaires** (une issue peut être rouverte avec une demande, ex. « Refais un test ») : `gh issue list --state open`.
2. **Réserver** l'issue avant de commencer : s'assigner + statut « In progress » (deux Claude ne travaillent jamais sur la même issue) :
   ```bash
   gh issue edit <N> --add-assignee @me
   ITEM=$(gh project item-list 1 --owner Massilia-Peche-Club --limit 300 --format json --jq '.items[] | select(.content.number==<N>) | .id')
   gh project item-edit --id "$ITEM" --project-id PVT_kwDOE1YsI84Bi658 --field-id PVTSSF_lADOE1YsI84Bi658zhhxL-M --single-select-option-id 47fc9ee4   # In progress
   ```
3. **Branche** depuis `develop` à jour : `git checkout develop && git pull && git checkout -b fix/<N>-mot-cle` (ou `feat/…`, `docs/…`, `chore/…`).
4. **Corriger**, vérifier (`npx tsc --noEmit -p server`, `-p client`, `npx vite build` dans `client/`), mettre à jour `docs/` si le comportement change.
5. **Commit** `fix(#N): description courte` (terminer par la ligne `Co-Authored-By` fournie par Claude Code), puis :
   ```bash
   git push -u origin fix/<N>-mot-cle
   gh pr create --base develop --title "fix(#N): …" --body "Corrige #N …"
   gh pr merge --squash --delete-branch      # fusion → déploiement auto sur dev.weekook.com
   ```
   `develop` est protégée : **aucun push direct**, tout passe par une pull request. Si la fusion est refusée pour conflit : `git pull origin develop` dans la branche, résoudre, repousser.
6. Vérifier le déploiement (`gh run list --branch develop --limit 1`) puis le comportement sur dev.weekook.com.
7. **Commentaire** sur l'issue (format ci-dessous) puis statut **« In review »** — **ne jamais fermer** l'issue : un **autre associé** que l'auteur vérifie sur dev et la passe en « Done ».
   ```bash
   gh issue comment <N> --body-file <fichier.md>
   gh project item-edit --id "$ITEM" --project-id PVT_kwDOE1YsI84Bi658 --field-id PVTSSF_lADOE1YsI84Bi658zhhxL-M --single-select-option-id 5ef0dc97   # In review
   ```
   Si une issue a été rouverte : une automatisation la remet en « Backlog » ~10 s après → réappliquer le statut ensuite et vérifier (`gh issue view <N> --json projectItems`).
   Statuts : Specifications `f971fb55` · Backlog `f75ad846` · In progress `47fc9ee4` · In review `5ef0dc97` · Done `98236657`.

Format du commentaire (lisible par quelqu'un qui ne connaît pas le code) :
```
## Correction — commit `<sha>`

### Contexte
Ce que l'utilisateur vivait avant et pourquoi c'était un problème.

### Ce qui a été modifié
**`chemin/complet/du/fichier.ts`**
Ce qui a changé et pourquoi cela résout le problème (un paragraphe par fichier).
```
Projet de suivi : https://github.com/orgs/Massilia-Peche-Club/projects/1 (privé — être connecté à GitHub).

### Arrivée d'un associé (à faire une fois)
1. `git clone https://github.com/Massilia-Peche-Club/weekook.git` puis `cd weekook && git checkout develop`
2. Copier le `.env` depuis le coffre Proton Pass dans un fichier `.env` à la racine du dépôt (sa `DATABASE_URL` pointe vers `127.0.0.1:3307`, le tunnel)
3. `npm install` puis `npm run db:generate`
4. `gh auth login` (compte GitHub personnel)
5. Clé SSH : `ssh-keygen -t ed25519 -C "<prénom>-weekook"`, envoyer la **clé publique** (`~/.ssh/id_ed25519.pub`) à un associé qui l'ajoute dans `~/.ssh/authorized_keys` de l'utilisateur `admin` du serveur ; tester `ssh admin@91.99.128.31 'echo ok'` (indispensable : le tunnel vers la base passe par cette clé) — procédure détaillée (Mac/Windows, installation sur le serveur, retrait d'un accès, dépannage) : `docs/GUIDE_DEPLOIEMENT.md` § 1.1 « Accès SSH au serveur »
6. `npm run dev` → les 3 processus `db` (tunnel), `api`, `web` démarrent ; http://localhost:5173 doit afficher le site
7. `claude` dans le dossier du dépôt, puis `/login` avec son compte Claude personnel

## Sécurité
- Le dépôt est **public** : tout ce qui est commité (y compris l'historique) est lisible par tous.
- Les points de sécurité en cours (infrastructure, accès) sont suivis dans la note sécurisée **« Sécurité — points ouverts »** du coffre Proton Pass, **pas** dans le dépôt ni dans les issues GitHub (publiques).
- DMARC en `p=none` : passer en `p=quarantine` une fois les envois vérifiés.

## Avant l'ouverture en production
- Stripe : clés live, `STRIPE_WEBHOOK_SECRET` de prod, test réel de paiement, webhook actif
- `.env` prod complet (`JWT_SECRET` fort et différent de dev, `CORS_ORIGIN`, `APP_URL`), `NODE_ENV=production`
- Sauvegardes automatiques de la base, logs PM2 avec rotation, CORS limité au domaine de prod
- Contenu : vraies photos, mentions légales / CGU / confidentialité (RGPD), favicon, balises og
- Compte admin en base de prod ; test complet inscription → réservation → paiement capturé
- Application mobile (React Native + Expo) : après stabilisation de la web app ; prérequis API (Bearer token, refresh token, push token)
