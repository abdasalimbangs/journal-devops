# Phase 1 — Les permissions de fichiers

> Le socle du DevOps moderne : terminal, permissions, systemd, réseau Linux, SSH, scripting Bash

**Dates :** 19 et 22 décembre 2026
**Mission :** Lab 2 — lire les permissions dans `/etc`, puis les manipuler sur mes propres fichiers dans `~/boutique`.
**Statut :** ✅ Lab 2 terminé (livrable : [`labs/phase-1-linux-systeme/permissions-etc.md`](../labs/phase-1-linux-systeme/permissions-etc.md))

---

## Ce que j'ai fait

1. J'ai lu les permissions de quatre fichiers de `/etc` avec `ls -l` et je les ai traduites en clair et en octal (`nftables.conf`, `hosts`, `shadow`, `sudoers`).
2. J'ai vérifié mes groupes avec `groups` et compris pourquoi `cat /etc/sudoers` m'est refusé.
3. J'ai découvert le **shebang** avec `head -3 /etc/nftables.conf`.
4. Dans `~/boutique`, j'ai créé un script `bonjour.sh`, constaté qu'il ne se lançait pas sans `x`, puis je l'ai rendu exécutable avec `chmod u+x`.
5. Je l'ai donné à root avec `sudo chown root:root`, j'ai constaté que je ne pouvais plus l'exécuter, puis je l'ai récupéré avec `sudo chown bangs-tech:bangs-tech`.

### Résultat final

```
$ ls -l bonjour.sh
-rwxrw-r-- 1 bangs-tech bangs-tech 46 déc.  22 12:37 bonjour.sh
$ ./bonjour.sh
Bonjour depuis mon script
```

---

## Les commandes apprises

| Commande | Rôle | Exemple |
|----------|------|---------|
| `ls -l`  | Afficher les permissions, le propriétaire et le groupe | `ls -l /etc/shadow` |
| `groups` | Lister les groupes dont je fais partie                 | `groups`            |
| `head -n` | Afficher les n premières lignes d'un fichier | `head -3 /etc/nftables.conf` |
| `chmod` (symbolique) | Ajouter (`+`), retirer (`-`) ou fixer (`=`) un droit pour `u`, `g`, `o` ou `a` | `chmod u+x bonjour.sh` |
| `chmod` (octal) | Fixer tous les droits d'un coup | `chmod 764 bonjour.sh` |
| `chown` | Changer le propriétaire et le groupe (demande `sudo`) | `sudo chown root:root bonjour.sh` |
| `sudo` | Lancer **une seule** commande en tant que root | `sudo cat /etc/sudoers` |
| `visudo` | Modifier `/etc/sudoers` sans risque (vérifie la syntaxe) | `sudo visudo` |

---

## Les notions clés

### Lire une ligne de permissions

```
-  rwx   rw-   r--   bangs-tech  bangs-tech  bonjour.sh
   └┬┘   └┬┘   └┬┘   └────┬───┘  └────┬───┘
 propriétaire groupe autres  propriétaire   groupe
```

- `r` = lire, `w` = modifier, `x` = exécuter, `-` = pas le droit.
- Octal : `r` = 4, `w` = 2, `x` = 1, on additionne par bloc → `rwxrw-r--` = **764**.

### La règle des trois blocs
Linux se pose les questions **dans l'ordre** et applique **un seul bloc**, le premier qui me correspond :
1. Suis-je le **propriétaire** du fichier ?
2. Sinon, suis-je dans le **groupe du fichier** (celui écrit sur la ligne, pas « un groupe important ») ?
3. Sinon → bloc **autres**.

➡️ Les mêmes lettres `rwx` donnent des droits différents selon **à qui appartient** le fichier.

### root, `sudo` et moi
- **root** peut tout faire : il ignore les droits `r` et `w`.
- **bangs-tech** est un utilisateur normal, mais il est dans le groupe `sudo`. Dans `/etc/sudoers`, la ligne `%sudo ALL=(ALL:ALL) ALL` lui permet de **devenir root le temps d'une commande**.
- Être dans le groupe `sudo` ≠ être root ≠ être dans le groupe `root`.
- **Principe du moindre privilège** : on travaille en utilisateur normal et on n'utilise `sudo` que quand c'est nécessaire, pour limiter les dégâts en cas d'erreur ou d'attaque.
- ⚠️ Être dans le groupe `docker` revient presque à être root.

### Le shebang `#!`
- C'est la première ligne d'un script : elle indique **quel programme** doit le lire (`#!/bin/bash`, `#!/usr/bin/env python3`, `#!/usr/sbin/nft -f`).
- Pour lancer un fichier avec `./fichier`, il faut **un shebang ET le droit `x`**.
- C'est pour ça que `/etc/nftables.conf` est en 755 : c'est un fichier de config **et** un script qui charge les règles du pare-feu.

### Pourquoi `/etc/shadow` est verrouillé (640)
Il contient les empreintes des mots de passe. Seul root peut le modifier, seul le groupe `shadow` peut le lire, et les autres n'y ont aucun accès. Ainsi, personne ne peut copier les empreintes pour essayer de casser les mots de passe hors ligne.

---

## 🐛 Mes erreurs (et ce qu'elles m'ont appris)

### Erreur 1 : « je n'ai pas accès à sudoers, donc je ne suis pas dans le groupe sudo »
Faux : `groups` montrait bien `sudo`. Le fichier appartient au groupe **`root`**, et je n'en fais pas partie, donc Linux m'applique le bloc **autres** (`---`).
➡️ **Leçon :** regarder **le groupe écrit sur le fichier**, puis le comparer à ma liste `groups`.

### Erreur 2 : croire que j'étais dans le groupe `root`
J'ai relu ma liste trop vite : `bangs-tech adm cdrom sudo dip plugdev users lpadmin docker`. `root` n'y est pas.
➡️ **Leçon :** `sudo`, `adm` et `root` sont trois groupes différents.

### Erreur 3 : « j'ai fait sudo, donc je suis root »
Après `sudo chown root:root bonjour.sh`, j'ai lancé `./bonjour.sh` et j'ai pensé être root. Mais `sudo` ne vaut que pour **la commande qui le suit**. J'étais redevenu bangs-tech, donc j'étais dans **autres** (`r--`), sans le `x`.
➡️ **Leçon :** le `x` appartenait au bloc de root, pas au mien.

### Erreur 4 : le nom du groupe
J'ai appelé le groupe de `bonjour.sh` « dev ». En fait, c'est `bangs-tech` : sur Ubuntu, chaque utilisateur a un groupe personnel à son nom.
➡️ **Leçon :** lire la ligne `ls -l` mot par mot.

### Erreur 5 : une faute de frappe
`./bonjour.s` → « Aucun fichier ou dossier de ce nom ». C'est un message différent de « Permission non accordée ».
➡️ **Leçon :** lire attentivement le message d'erreur, il dit exactement ce qui ne va pas. Et utiliser **Tab**.

---

## ✍️ En une phrase

J'ai compris que les permissions dépendent du propriétaire et du groupe : les mêmes lettres `rwx` ne donnent pas les mêmes droits selon que je suis le propriétaire, que je fais partie du groupe du fichier ou que je tombe dans « autres ». Je sais maintenant les lire, les traduire en octal, les modifier avec `chmod` et `chown`, et je sais que `sudo` me rend root pour une seule commande, pas en permanence.

## ❓ Questions qui me restent

Aucune pour le moment. Au départ, je trouvais injuste de ne pas être root sur ma propre machine. Cela m'a permis de comprendre le **principe du moindre privilège** : j'ai déjà tous les pouvoirs grâce à `sudo`, mais je ne les utilise que quand c'est nécessaire. C'est très clair.

## ⏭️ Prochaine étape
- [ ] Commiter le journal et le livrable du Lab 2
- [ ] Réussir le quiz du chapitre (≥ 80 %)
- [ ] Chapitre suivant : **systemd** (services)
