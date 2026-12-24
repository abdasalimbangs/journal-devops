# Lab 2 : lire les permissions dans `/etc`

### 🎯 Objectif

Savoir décoder n'importe quelle ligne de permissions et comprendre pourquoi certains fichiers sont plus protégés que d'autres. Aucun risque : cet atelier ne fait que lire.

### 📋 Énoncé

1. Lancer `ls -la /etc/` et repérer trois fichiers aux permissions visiblement différentes.
2. Pour chacun, décomposer la ligne : que peut faire le propriétaire, le groupe, les autres ? Traduire le `rwx` en mots.
3. Exécuter `ls -l /etc/shadow`. Noter ses permissions et son propriétaire.
4. Se demander pourquoi `/etc/shadow`, qui contient les mots de passe, est aussi restrictif.
5. Traduire une des lignes en notation octale (par exemple `rwxr-x---` = 750).

**Livrable :** un court tableau donnant, pour chaque fichier observé, sa ligne de permissions, sa traduction en clair (propriétaire / groupe / autres) et sa notation octale, plus une phrase expliquant pourquoi `/etc/shadow` est verrouillé.

### ✅ Livrable

Tiré de `ls -la /etc/` : quatre fichiers aux permissions bien différentes, dont `/etc/shadow`.
------------------------------------------------------------------------------------------------------------------------------------
|        Fichier       | Permissions  | Propriétaire / groupe | Propriétaire             |    Groupe      | Autres         | Octal |
|----------------------|--------------|-----------------------|--------------------------|----------------|----------------|-------|
| `/etc/nftables.conf` | `-rwxr-xr-x` | root / root           | lire, modifier, exécuter | lire, exécuter | lire, exécuter | 755   |
| `/etc/hosts`         | `-rw-r--r--` | root / root           | lire, modifier           | lire seulement | lire seulement | 644   |
| `/etc/shadow`        | `-rw-r-----` | root / shadow         | lire, modifier           | lire seulement | aucun accès    | 640   |
| `/etc/sudoers`       | `-r--r-----` | root / root           | lire seulement           | lire seulement | aucun accès    | 440   |
------------------------------------------------------------------------------------------------------------------------------------
### 🧮 Calcul de l'octal

`r` = 4, `w` = 2, `x` = 1, et on additionne par bloc de trois lettres.

Exemple avec `/etc/shadow` : `rw-` = 4+2 = **6**, `r--` = **4**, `---` = **0**, donc **640**.

### 🔒 Pourquoi `/etc/shadow` est verrouillé

Il contient les empreintes (*hashes*) des mots de passe de tous les comptes. Seul root peut le modifier, et seul le groupe `shadow` peut le lire, ce qui sert aux outils d'authentification. Les autres utilisateurs n'y ont aucun accès, pour qu'un attaquant ne puisse pas copier ces empreintes et chercher à casser les mots de passe hors ligne.

Pour comparer : `/etc/passwd` est en **644**, lisible par tous, parce qu'il ne contient plus aucun mot de passe, seulement un `x` qui renvoie vers `/etc/shadow`.
