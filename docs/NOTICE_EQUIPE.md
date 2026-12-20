# Notice équipe — travailler sur Weekook avec Claude

Pour Guillaume, Pierre et Wil. Une page, l'essentiel.

## 1. Première fois

Suivre la section **« Arrivée d'un associé »** du fichier `CLAUDE.md` (à la racine du projet) : cloner le projet, récupérer le `.env` dans le coffre Proton Pass « Weekook », installer, créer sa clé SSH (pas à pas Mac/Windows : `docs/GUIDE_DEPLOIEMENT.md`, § « Accès SSH au serveur »). Comptez 30 minutes.

## 2. Au quotidien

```bash
cd weekook          # le dossier du projet
git checkout develop && git pull
claude              # ouvre Claude Code (votre compte personnel)
```

Ensuite, on parle à Claude en français, normalement. Il connaît le projet et les règles de l'équipe (`CLAUDE.md`).

| Je veux… | Je dis à Claude |
|---|---|
| Savoir où on en est | « Où en est-on ? » |
| Corriger un bug signalé | « Corrige l'issue #86 » |
| Une nouvelle fonctionnalité | « Ajoute un filtre par note dans la recherche » — Claude crée l'issue s'il n'y en a pas |
| Signaler un problème sans le corriger | « Crée une issue : le bouton Réserver ne marche pas sur mobile » |
| Vérifier le travail des autres | « Quelles issues sont en In review ? » |
| Tester le site en local | « Lance le site en local » (ou `npm run dev`, puis http://localhost:5173) |

**Ce que Claude fait seul** : créer l'issue et se l'assigner, coder sur une branche, ouvrir et fusionner la pull request (ce qui met à jour dev.weekook.com), commenter l'issue et la passer en **« In review »**.

**Ce qu'il vous demande** : toute action irréversible ou sensible (suppression, modification des données de la base, paiement, compte, mot de passe).

## 3. Vérifier et valider (« In review » → « Done »)

1. Ouvrir le tableau : https://github.com/orgs/Massilia-Peche-Club/projects/1 (être connecté à GitHub), vue **« In review »**.
2. Lire le commentaire de correction de l'issue, puis tester sur **dev.weekook.com**.
3. **C'est bon** → passer l'issue en **« Done »**. **Ce n'est pas bon** → commenter ce qui ne va pas et la remettre en **« Backlog »** (son auteur ou son Claude la reprend).

On ne valide jamais sa propre issue : c'est un autre associé qui vérifie.

## 4. Les 5 règles d'or

1. **Une issue = une personne.** Avant de commencer, l'issue est assignée et passe en « In progress » (Claude le fait). Si elle est déjà assignée à un autre, on n'y touche pas.
2. **Jamais de push direct sur `develop`** : tout passe par une pull request (GitHub le bloque de toute façon).
3. **La base de dev est commune** : prévenir les deux autres avant toute modification de données ou de structure.
4. **Le projet est public** : aucun mot de passe, clé ou adresse perso dans le code, les docs ou les issues. Les secrets vont dans le coffre Proton Pass.
5. **Doc à jour** : quand le comportement du site change, la doc (`docs/`) change dans la même pull request (Claude s'en charge).

## 5. En cas de souci

| Situation | Que faire |
|---|---|
| Claude signale un conflit au moment de fusionner | « Résous le conflit avec develop » |
| dev.weekook.com ne reflète pas le changement | « Vérifie le dernier déploiement » |
| `npm run dev` échoue sur la base de données | Vérifier que `ssh admin@91.99.128.31 'echo ok'` affiche `ok` (sinon : dépannage SSH du `GUIDE_DEPLOIEMENT.md`), puis relancer |
| Un secret a changé | Le mettre à jour d'abord dans le coffre, puis prévenir les autres |
| Doute sur une action proposée par Claude | Répondre « non » et demander des explications : rien d'irréversible ne se fait sans accord |
