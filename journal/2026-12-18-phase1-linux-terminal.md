# Phase 1 — Terminal & système de fichiers

> Le socle du DevOps moderne : terminal, permissions, systemd, réseau Linux, SSH, scripting Bash

**Dates :** 18 et 19 décembre 2026
**Mission :** Cartographie ta première machine — organiser le projet d'une boutique de Madina dans `~/boutique/{scripts,logs,config}`, sans quitter la ligne de commande.
**Statut :** ✅ Mission pratique terminée — ⬜ quiz à passer

---

## Ce que j'ai fait

1. Je me suis repéré avec `pwd`, `cd` et `ls -la`.
2. J'ai créé l'arborescence avec `mkdir -p ~/boutique/{scripts,logs,config}`.
3. J'ai déplacé `sauvegarde.sh` dans `scripts/` avec `mv`.
4. J'ai créé `config/app.conf` avec `touch`, puis je l'ai copié en `app.conf.bak` avec `cp`.
5. J'ai supprimé la copie avec `rm` et les dossiers parasites avec `rmdir`.
6. J'ai vérifié le résultat avec `ls -R ~/boutique`.

### Résultat final

```
/home/bangs-tech/boutique:
config  logs  scripts

/home/bangs-tech/boutique/config:
app.conf

/home/bangs-tech/boutique/logs:

/home/bangs-tech/boutique/scripts:
sauvegarde.sh
```

---

## Les commandes apprises
-----------------------------------------------------------------------------------------------------------------------
| Commande   |                 Rôle                                              |             Exemple                |
|------------|-------------------------------------------------------------------|------------------------------------|
| `pwd`      | Afficher le dossier où je suis                                    | `pwd` → `/home/bangs-tech`         |
| `cd`       | Me déplacer (`cd` seul = retour au home, `cd ..` = remonter)      | `cd ~boutique`                     |
| `ls -la`   | Lister en détail, fichiers cachés compris                         | `ls -la ~/boutique/config`         |
| `ls -R`    | Lister récursivement (chaque sous-dossier)                        | `ls -R ~/boutique`                 |
| `mkdir -p` | Créer un dossier et ses parents, sans erreur s'il existe          | `mkdir -p ~/boutique/logs`         |
| `touch`    | Créer un fichier vide                                             | `touch ~/boutique/config/app.conf` |
| `cp`       | **Copier** : l'original reste (→ 2 fichiers)                      | `cp app.conf app.conf.bak`         |
| `mv`       | **Déplacer** ou **renommer** : l'original disparaît (→ 1 fichier) | `mv sauvegarde.sh scripts/`        |
| `rm`       | Supprimer un fichier (pas de corbeille !)                         | `rm app.conf.bak`                  |
| `rmdir`    | Supprimer un dossier **vide** (plus sûr que `rm -r`)              | `rmdir ~/logs,`                    |
| `rm -ri`   | Supprimer un dossier et son contenu, avec confirmation            | `rm -ri ~/dossier`                 |
-----------------------------------------------------------------------------------------------------------------------
---

## Les notions clés

### Chemin absolu vs relatif
- **Absolu** : commence par `/` (ou `~`), il marche depuis n'importe où → `/home/bangs-tech/boutique`
- **Relatif** : part du dossier où je suis → `boutique`, `../config`
- `.` = le dossier courant, `..` = le dossier parent

### Le tilde `~`
- Ce n'est **pas un dossier** : c'est un raccourci que bash remplace par mon dossier personnel (`$HOME` = `/home/bangs-tech`) **avant** d'exécuter la commande. C'est l'**expansion du tilde**.
- Entre guillemets simples, il n'est **pas** remplacé : `echo '~'` affiche `~`.
- `~nom` = le home de l'utilisateur *nom* (différent de `~/nom` !).
- Clavier AZERTY : `AltGr + é`.

### Les accolades `{}`
- Bash « déplie » `{a,b,c}` avant d'exécuter : c'est l'**expansion des accolades**.
- `mkdir ~/boutique/{scripts,logs}` devient `mkdir ~/boutique/scripts ~/boutique/logs`.
- ⚠️ **Jamais d'espaces** à l'intérieur des accolades.

---

## 🐛 Mes erreurs (et ce qu'elles m'ont appris)

### Erreur 1 : le dossier créé au mauvais endroit
J'ai tapé `mkdir boutique` alors que j'étais dans `~/Bureau/journal-devops`. Comme c'est un chemin **relatif**, le dossier a été créé là, et pas dans `~`.
➡️ **Leçon :** vérifier avec `pwd` avant de créer, ou utiliser un chemin absolu (`~/boutique`).

### Erreur 2 : des espaces dans les accolades
J'ai tapé `mkdir -p ~/boutique/{scripts, logs, config}`. Pour bash, un **espace sépare les arguments**, donc il a reçu 3 arguments et n'a pas déplié les accolades :
- `~/boutique/{scripts,` → un dossier au nom bizarre dans `boutique`
- `logs,` et `config}` → deux dossiers créés dans `~` (chemins relatifs !)

➡️ **Leçon :** pas d'espace dans `{}`. Pour supprimer des noms avec des caractères spéciaux, les mettre entre guillemets simples **en laissant `~` dehors** : `rmdir ~/boutique/'{scripts,'`

### Erreur 3 : j'ai failli supprimer le mauvais dossier
J'ai tapé `rm scripts` alors que le dossier à supprimer était `{scripts,`. `rm` a refusé (c'était un dossier), heureusement.
➡️ **Leçon :** **toujours relire le nom exact avant un `rm`**, et regarder d'abord avec `ls`.

### Erreur 4 : une faute de frappe
`mv sauvegard.sh backup.sh` → il manquait un `e`.
➡️ **Leçon :** utiliser la touche **Tab** pour l'autocomplétion. Si rien ne se complète, c'est que le fichier n'existe pas à cet endroit.

---

## ✍️ En une phrase

J'ai compris la différence entre un chemin absolu et un chemin relatif, ce qu'est vraiment le tilde `~` (un raccourci vers mon dossier personnel, pas un dossier), et je maîtrise les commandes de base pour me repérer et organiser des fichiers : `pwd`, `cd`, `ls -la`, `ls -R`, `mkdir`, `cp`, `mv` et `rm`.

## ❓ Questions qui me restent

Aucune pour le moment : tout ce que j'ai pratiqué dans ce chapitre est clair pour moi.

## ⏭️ Prochaine étape
- [*] Déposer la sortie de `ls -R ~/boutique` dans le devoir 📤 Preuve de mission
- [*] Réussir le quiz du chapitre (≥ 80 %)
- [*] Chapitre suivant : les **permissions** (`rw-rw-r--`, `chmod`, `chown`)
