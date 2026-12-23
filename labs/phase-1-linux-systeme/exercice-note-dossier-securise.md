# Exercice noté : explorer et sécuriser un dossier

**À rendre :** dimanche 10 janvier 2027, 23h59

### 🎯 Objectif

Créer une arborescence de projet, un utilisateur et un groupe, puis protéger un dossier sensible en réglant ses permissions et son groupe.

### 📋 Énoncé

Sur le playground Ubuntu de Killercoda (celui du bac à sable ; on y est root, donc sans `sudo`) ou sur sa propre machine Linux (VM ou WSL) :

1. Créer une arborescence `projet/{src,logs,config}`.
2. Créer un utilisateur `testuser` et un groupe `devs`.
3. Donner au dossier `config` les droits **750** (propriétaire : tout, groupe : lecture et exécution, autres : rien) et le groupe `devs`.

**Livrable :** capture de `ls -la` + les commandes utilisées.

### ✅ Livrable

Réalisé sur ma machine Ubuntu (utilisateur `bangs-tech`, donc avec `sudo` pour les commandes d'administration).

#### Commandes utilisées

```bash
# 1. Arborescence du projet
cd ~
mkdir -p projet/{src,logs,config}

# 2. Utilisateur et groupe
sudo groupadd devs              # le groupe existait déjà sur ma machine
sudo useradd -m testuser        # crée testuser et son dossier /home/testuser
grep devs /etc/group            # vérification

# 3. Droits 750 et groupe devs sur config
cd ~/projet
chmod 750 config                # pas besoin de sudo : je suis propriétaire
sudo chown bangs-tech:devs config   # sudo obligatoire : je ne suis pas membre de devs
```

#### Résultat : `ls -la` dans `~/projet`

```
total 20
drwxrwxr-x  5 bangs-tech bangs-tech 4096 déc.  22 16:42 .
drwxr-x--- 40 bangs-tech bangs-tech 4096 déc.  23 15:30 ..
drwxr-x---  2 bangs-tech devs       4096 déc.  22 16:42 config
drwxrwxr-x  2 bangs-tech bangs-tech 4096 déc.  22 16:42 logs
drwxrwxr-x  2 bangs-tech bangs-tech 4096 déc.  22 16:42 src
```

`config` est en `drwxr-x---`, ce qui donne :
- propriétaire `bangs-tech` : `rwx` = 7
- groupe `devs` : `r-x` = 5
- autres : `---` = 0

#### Erreur rencontrée et correction

J'avais d'abord tapé `sudo chown testuser:devs config`. J'ai donc changé le propriétaire, ce que l'énoncé ne demandait pas. Résultat : `ls config` m'était refusé. Je n'étais plus propriétaire et je n'étais pas dans `devs`, donc je tombais dans « autres » (`---`). J'ai corrigé avec `sudo chown bangs-tech:devs config`.

#### Pour aller plus loin

- `testuser` n'était pas dans `devs`, il tombait donc dans « autres » et n'avait aucun accès à `config`. Je l'ai ajouté avec `sudo usermod -aG devs testuser`. Sans `-a`, `-G` **remplace** tous ses groupes secondaires au lieu d'en ajouter un.
- Malgré ça, `sudo -u testuser ls /home/bangs-tech/projet/config` donne « Permission non accordée ». Il faut le droit `x` sur **chaque dossier du chemin**. Or `/home/bangs-tech` est en `drwxr-x---`, et testuser est dans « autres » pour ce dossier. Un dossier partagé devrait plutôt être placé dans `/srv` ou `/opt`.
