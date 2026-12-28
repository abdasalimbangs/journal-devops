# Phase 1 — Linux & système

> Le socle du DevOps moderne : terminal, permissions, systemd, réseau Linux, SSH, scripting Bash

| # | Lab | Statut |
|---|---|---|
| 1 | [Terminal & système de fichiers](#lab-1--terminal--système-de-fichiers) | ✅ |
| 2 | Permissions (`chmod`, `chown`) | ✅ |
| 3 | [Processus, services & logs](#lab-3--processus-services--logs) | ✅ |

---

## Lab 1 : Terminal & système de fichiers

### 🎯 Objectif

Se repérer dans l'arborescence Linux et organiser les fichiers d'un projet uniquement en ligne de commande : créer, copier, déplacer et supprimer des dossiers et des fichiers.

### 📋 Énoncé

> On te donne un serveur Linux tout neuf pour une boutique de Madina : à toi de t'y repérer et d'y organiser proprement les fichiers d'un projet.

**Livrable :** une arborescence `~/boutique/{scripts,logs,config}`, avec au moins un fichier déplacé, affichée par `ls -R ~/boutique`.

**Compétences visées :**
- Savoir où l'on est (`pwd`) et se déplacer (`cd`)
- Distinguer un chemin absolu (commence par `/`) d'un chemin relatif
- Créer, copier, déplacer et supprimer (`mkdir`, `cp`, `mv`, `rm`)
- Lire une arborescence (`ls -la`, `ls -R`)

### 🛠️ Solution pas à pas

**1. Se repérer**

```bash
cd ~          # aller dans son dossier personnel (équivaut à "cd" seul)
pwd           # → /home/<utilisateur>
ls -la        # lister en détail, fichiers cachés compris
```

**2. Créer l'arborescence en une commande**

```bash
mkdir -p ~/boutique/{scripts,logs,config}
```

- `-p` crée les dossiers parents si besoin et ne renvoie pas d'erreur si le dossier existe déjà.
- `{scripts,logs,config}` est déplié par bash en trois chemins (*brace expansion*).
- ⚠️ Il ne faut **aucun espace** dans les accolades.

**3. Créer un script, puis le déplacer dans `scripts/`**

```bash
touch ~/boutique/sauvegarde.sh
mv ~/boutique/sauvegarde.sh ~/boutique/scripts/
```

**4. Créer un fichier de config et en faire une copie de sauvegarde**

```bash
touch ~/boutique/config/app.conf
cp ~/boutique/config/app.conf ~/boutique/config/app.conf.bak
```

**5. Supprimer la copie**

```bash
rm ~/boutique/config/app.conf.bak
```

**6. Vérifier**

```bash
ls -la ~/boutique/config
ls -R ~/boutique
```

### ✅ Résultat attendu

```
/home/<utilisateur>/boutique:
config  logs  scripts

/home/<utilisateur>/boutique/config:
app.conf

/home/<utilisateur>/boutique/logs:

/home/<utilisateur>/boutique/scripts:
sauvegarde.sh
```

### 📌 Aide-mémoire
------------------------------------------------------------------------------------------
|      Commande                  |                            Rôle                       |
|--------------------------------|-------------------------------------------------------|
| `pwd`                          | Afficher le dossier courant                           |
| `cd <chemin>` / `cd ..` / `cd` | Se déplacer / remonter d'un niveau / revenir au home  |
| `ls -la`                       | Lister en détail, fichiers cachés compris             |
| `ls -R`                        | Lister récursivement                                  |
| `mkdir -p`                     | Créer un dossier et ses parents                       |
| `touch`                        | Créer un fichier vide                                 |
| `cp <src> <dest>`              | Copier (l'original reste)                             |
| `mv <src> <dest>`              | Déplacer ou renommer (l'original disparaît)           |
| `rm`                           | Supprimer un fichier (pas de corbeille)               |
| `rmdir`                        | Supprimer un dossier **vide**                         |
| `rm -ri`                       | Supprimer un dossier et son contenu, avec confirmation|
------------------------------------------------------------------------------------------
### ⚠️ Pièges à éviter

- **Chemin relatif au mauvais endroit :** `mkdir boutique` crée le dossier là où l'on se trouve. Vérifier avec `pwd`, ou utiliser `~/boutique`.
- **Espaces dans les accolades :** `{scripts, logs}` n'est pas déplié et crée des dossiers aux noms bizarres.
- **Tilde entre guillemets :** `'~/dossier'` n'est pas remplacé par le home. Il faut laisser `~` hors des guillemets : `~/'nom bizarre'`.
- **`rm` sans vérifier :** toujours regarder avec `ls` avant de supprimer, et préférer un chemin absolu.
- **Fautes de frappe :** utiliser la touche `Tab` pour l'autocomplétion.

### 🔗 Voir aussi

- Journal : [2026-12-18 — Terminal & système de fichiers](../../journal/2026-12-18-phase1-linux-terminal.md)

---

## Lab 3 : Processus, services & logs

### 🎯 Objectif

Reprendre la main sur une machine Linux : trouver et arrêter un processus, vérifier l'état d'un service et lire ses logs.

### 📋 Énoncé

Sur le terminal Ubuntu de Killercoda, simuler un processus qui traîne et reprendre la main :

1. `sleep 600 &` : lancer une tâche en arrière-plan.
2. `ps aux | grep sleep` : trouver son PID.
3. `kill <PID>` : l'arrêter (remplacer `<PID>` par le numéro trouvé).
4. `ps aux | grep sleep` : confirmer qu'elle a disparu.
5. `journalctl -n 20 --no-pager` ou `tail -n 20 /var/log/syslog` : lire les derniers événements système.
6. `systemctl status cron -n 2` puis `journalctl -u cron -n 5 --no-pager` : vérifier un service et lire ses derniers logs.

Le service `cron` tourne déjà sur la machine. `nginx` n'est pas installé : l'exercice noté le fait installer.

**Livrable :** `ps` avant et après l'arrêt du processus, le statut d'un service et ses derniers logs.

### 🔗 Voir aussi

- Journal : [2026-12-24 — Processus, services et logs](../../journal/2026-12-24-phase1-processus-services-logs.md)
- Exercice noté : [diagnostiquer un service en panne](exercice-note-diagnostic-nginx.md)
