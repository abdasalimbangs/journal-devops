# Phase 1 — Les permissions de fichiers

> Le socle du DevOps moderne : terminal, permissions, systemd, réseau Linux, SSH, scripting Bash

**Dates :** 19, 22 et 23 décembre 2026
**Mission :** Lab 2 — lire les permissions dans `/etc`, puis les manipuler sur mes propres fichiers dans `~/boutique`. Ensuite, exercice noté : sécuriser un dossier de projet avec un utilisateur et un groupe.
**Statut :** ✅ Lab 2 terminé (livrable : [`labs/phase-1-linux-systeme/permissions-etc.md`](../labs/phase-1-linux-systeme/permissions-etc.md))
✅ Exercice noté terminé (livrable : [`labs/phase-1-linux-systeme/exercice-note-dossier-securise.md`](../labs/phase-1-linux-systeme/exercice-note-dossier-securise.md), à rendre le 10 janvier 2027)
✅ Quiz du chapitre fait

---

## Ce que j'ai fait

1. J'ai lu les permissions de quatre fichiers de `/etc` avec `ls -l` et je les ai traduites en clair et en octal (`nftables.conf`, `hosts`, `shadow`, `sudoers`).
2. J'ai vérifié mes groupes avec `groups` et compris pourquoi `cat /etc/sudoers` m'est refusé.
3. J'ai découvert le **shebang** avec `head -3 /etc/nftables.conf`.
4. Dans `~/boutique`, j'ai créé un script `bonjour.sh`, constaté qu'il ne se lançait pas sans `x`, puis je l'ai rendu exécutable avec `chmod u+x`.
5. Je l'ai donné à root avec `sudo chown root:root`, j'ai constaté que je ne pouvais plus l'exécuter, puis je l'ai récupéré avec `sudo chown bangs-tech:bangs-tech`.
6. **Exercice noté (23/12) :** j'ai créé `~/projet/{src,logs,config}`, le groupe `devs` et l'utilisateur `testuser`. J'ai mis `config` en 750 avec le groupe `devs`, puis j'ai ajouté `testuser` dans `devs` avec `usermod -aG`.
7. J'ai testé l'accès de `testuser` avec `sudo -u testuser`. Il est bloqué dès `/home/bangs-tech`, avant même d'arriver à `config`.
8. J'ai fait le quiz du chapitre (8 questions), puis un rattrapage sur les points ratés.

### Résultat final

```
$ ls -l bonjour.sh
-rwxrw-r-- 1 bangs-tech bangs-tech 46 déc.  22 12:37 bonjour.sh
$ ./bonjour.sh
Bonjour depuis mon script
```

---

## Les commandes apprises
--------------------------------------------------------------------------------------------------------------------------------------------
|      Commande        |                              Rôle                                              |                  Exemple         |
|----------------------|--------------------------------------------------------------------------------|----------------------------------|
| `ls -l`              | Afficher les permissions, le propriétaire et le groupe                         | `ls -l /etc/shadow`              |
| `groups`             | Lister les groupes dont je fais partie                                         | `groups`                         |
| `head -n`            | Afficher les n premières lignes d'un fichier                                   | `head -3 /etc/nftables.conf`     |
| `chmod` (symbolique) | Ajouter (`+`), retirer (`-`) ou fixer (`=`) un droit pour `u`, `g`, `o` ou `a` | `chmod u+x bonjour.sh`           |
| `chmod` (octal)      | Fixer tous les droits d'un coup                                                | `chmod 764 bonjour.sh`           |
| `chown`              | Changer le propriétaire et le groupe (demande `sudo`)                          | `sudo chown root:root bonjour.sh`|
| `sudo`               | Lancer **une seule** commande en tant que root                                 | `sudo cat /etc/sudoers`          |
| `visudo`             | Modifier `/etc/sudoers` sans risque (vérifie la syntaxe)                       | `sudo visudo`                    |
| `groupadd`           | Créer un groupe                                                                | `sudo groupadd devs`             |
| `useradd -m`         | Créer un utilisateur et son dossier personnel                                  | `sudo useradd -m testuser`       |
| `usermod -aG`        | **Ajouter** un utilisateur à un groupe, sans lui retirer les autres            | `sudo usermod -aG devs testuser` |
| `grep`               | Chercher une ligne dans un fichier                                             | `grep devs /etc/group`           |
| `sudo -u`            | Lancer une commande **en tant qu'un autre utilisateur**                        | `sudo -u testuser ls config`     |
--------------------------------------------------------------------------------------------------------------------------------------------
---

## Les notions clés

### Lire une ligne de permissions

```
-   rwx       rw-       r--      bangs-tech     bangs-tech  bonjour.sh
    └┬┘       └┬┘       └┬┘      └────┬───┘     └────┬───┘
propriétaire  groupe   autres   propriétaire      groupe
```

- `r` = lire, `w` = modifier, `x` = exécuter, `-` = pas le droit.
- Octal : `r` = 4, `w` = 2, `x` = 1, on additionne par bloc → `rwxrw-r--` = **764**.

### La règle des trois blocs
Linux se pose les questions **dans l'ordre** et applique **un seul bloc**, le premier qui me correspond :
1. Suis-je le **propriétaire** du fichier ?
2. Sinon, suis-je dans le **groupe du fichier** (celui écrit sur la ligne, pas « un groupe important ») ?
3. Sinon → bloc **autres**.

➡️ Les mêmes lettres `rwx` donnent des droits différents selon **à qui appartient** le fichier.

⚠️ Deux pièges :
- Si je suis propriétaire, Linux s'arrête là. Avec `----rwx---`, le propriétaire n'a **aucun** droit, même s'il est aussi dans le groupe.
- « Autres » ne veut pas dire « aucun droit » : il faut **lire le bloc autres**. Il peut valoir `---`, mais aussi `r-x` ou `rwx`.

**Ma méthode en 2 étapes :**
1. Qui suis-je par rapport à ce fichier ? Je m'arrête au premier bloc qui me correspond.
2. Je lis **uniquement** ce bloc.

### Les droits sur un dossier
Sur un dossier, les lettres n'ont pas le même sens que sur un fichier :
------------------------------------------------------------
| Droit |                 Sur un dossier                   |
|-------|--------------------------------------------------|
| `r`   | lister les noms (`ls`)                           |
| `w`   | créer ou supprimer des fichiers dedans           |
| `x`   | entrer et traverser (`cd`, accéder aux fichiers) |
------------------------------------------------------------

- `x` sans `r` : je peux faire `cd`, mais pas `ls`.
- `r` sans `x` : je vois les noms, mais je ne peux pas entrer.

### Il faut `x` sur chaque dossier du chemin
Pour atteindre `/home/bangs-tech/projet/config`, Linux vérifie **chaque dossier, de gauche à droite**, et il s'arrête au premier refus. Pour chaque dossier, je refais ma méthode en 2 étapes : on peut tomber dans des blocs différents selon le dossier.

🏢 Avoir la clé de la chambre ne sert à rien si on n'a pas celle de la porte de l'immeuble.

➡️ Un dossier partagé entre plusieurs utilisateurs se met dans `/srv` ou `/opt`, pas dans mon dossier personnel. Et on n'ouvre pas son dossier personnel avec `chmod` pour régler le problème.

### `usermod -G` contre `usermod -aG`
- `-G` **remplace** toute la liste des groupes secondaires.
- `-aG` (**a**ppend) **ajoute** un groupe à la liste.
- ⚠️ `sudo usermod -G docker bangs-tech` sans `-a` me sortirait du groupe `sudo` : je ne pourrais plus utiliser `sudo`, ni réparer l'erreur moi-même. **Toujours `-aG`.**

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

### Erreur 6 : changer le propriétaire au lieu du groupe (exercice noté)
J'ai tapé `sudo chown testuser:devs config` alors que l'énoncé demandait seulement de changer le groupe. Je n'étais plus propriétaire, et je n'étais pas dans `devs`, donc je tombais dans **autres** (`---`) : `ls config` m'était refusé. J'ai corrigé avec `sudo chown bangs-tech:devs config`.
➡️ **Leçon :** dans `chown proprio:groupe`, la partie avant `:` change le propriétaire. Pour ne changer que le groupe : `chown :devs` ou `chgrp devs`.

### Erreur 7 : le piège du bloc unique (quiz)
Avec `----rwx--- bob devs`, j'ai répondu que bob pouvait lire, parce que le groupe a `rwx`. Faux : bob est propriétaire, donc Linux lit le bloc propriétaire `---` et s'arrête.
➡️ **Leçon :** je ne cherche pas le bloc qui a des droits, je cherche **mon** bloc.

### Erreur 8 : croire que `cd` demande `r` (quiz)
Sur un dossier, `cd` demande `x`. `r` sert seulement à lister.

### Erreur 9 : oublier les dossiers parents (quiz)
J'ai dit que lea pouvait écrire dans `partage` (`rwxrwxrwx`), alors que le dossier parent `/srv/equipe` est en `drwx------`. C'était la même situation que `testuser` avec mon dossier personnel, vue le jour même.
➡️ **Leçon :** vérifier le `x` de **chaque** dossier du chemin.

### Erreur 10 : « autres = aucune chance » (rattrapage)
Je me suis trop corrigé : j'ai conclu que karim ne pouvait rien faire parce qu'il était dans « autres ». Mais le bloc autres de `/data/public` valait `rwx`.
➡️ **Leçon :** l'étape 1 me dit **quel** bloc lire, l'étape 2 me dit **ce qu'il contient**. Il faut faire les deux.

### Erreur 11 : `u` ne veut pas dire « autres » (quiz)
J'ai écrit `chmod u-w` pour retirer l'écriture au groupe et aux autres. Mais `u` = user = **propriétaire**. La bonne commande était `chmod go-w fichier`.

---

## ✍️ En une phrase

J'ai compris que les permissions dépendent du propriétaire et du groupe : les mêmes lettres `rwx` ne donnent pas les mêmes droits selon que je suis le propriétaire, que je fais partie du groupe du fichier ou que je tombe dans « autres ». Je sais maintenant les lire, les traduire en octal, les modifier avec `chmod` et `chown`, et je sais que `sudo` me rend root pour une seule commande, pas en permanence.

## ❓ Questions qui me restent

Aucune pour le moment. Au départ, je trouvais injuste de ne pas être root sur ma propre machine. Cela m'a permis de comprendre le **principe du moindre privilège** : j'ai déjà tous les pouvoirs grâce à `sudo`, mais je ne les utilise que quand c'est nécessaire. C'est très clair.

## ⏭️ Prochaine étape
- [x] Commiter le journal et le livrable du Lab 2
- [x] Exercice noté terminé et poussé
- [x] Quiz du chapitre : environ 4/8 au premier passage (objectif ≥ 80 % non atteint), puis rattrapage réussi (3/3). Points à surveiller : le bloc unique et les dossiers parents.
- [ ] Rendre l'exercice noté avant le **10 janvier 2027, 23h59**
- [ ] Chapitre suivant : **systemd** (services)

