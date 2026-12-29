# Phase 1 — Manipuler le texte et automatiser

> Le socle du DevOps moderne : terminal, permissions, systemd, réseau Linux, SSH, scripting Bash

**Date :** 29 décembre 2026
**Mission :** chapitre 3 — faire parler un fichier de logs : filtrer les erreurs, les compter, enregistrer le résultat et en faire un script.
**Statut :** ✅ Pratique terminée
⏳ Preuve de mission à déposer
⏳ Quiz du chapitre à passer

---

## Ce que j'ai fait

1. J'ai créé un petit log de boutique, `boutique.log`.
2. J'ai filtré les erreurs avec `grep`, puis avec `grep -i` : 3 lignes sans l'option, 4 avec.
3. J'ai enchaîné les commandes avec le pipe pour compter les erreurs du 29/12 : **3**.
4. J'ai découvert les redirections `>` et `>>`.
5. J'ai écrit le script `rapport.sh`, je l'ai rendu exécutable avec `chmod u+x`, corrigé avec `nano` puis exécuté.

### Résultat final

```bash
#!/bin/bash
# Compte les erreurs d'une journée
jour="2026-12-29"
echo "Rapport du $jour" > rapport.txt
grep -i "error" boutique.log | grep "$jour" | wc -l >> rapport.txt
cat rapport.txt
```

```
$ ./rapport.sh
Rapport du 2026-12-29
3
```

---

## Les commandes apprises

| Commande | Rôle | Exemple |
|---|---|---|
| `grep` | Garder les lignes qui contiennent un mot | `grep "ERROR" boutique.log` |
| `grep -i` | Ignorer majuscules et minuscules | `grep -i "error" boutique.log` |
| `\|` | Envoyer le résultat d'une commande à la suivante | `grep ... \| wc -l` |
| `wc -l` | Compter les lignes | `wc -l` |
| `>` | Écrire dans un fichier en remplaçant son contenu | `echo "titre" > rapport.txt` |
| `>>` | Ajouter à la fin d'un fichier | `echo "suite" >> rapport.txt` |
| `echo` | Afficher un texte | `echo "Bonjour"` |
| `nano` | Modifier un fichier (`Ctrl+O` enregistrer, `Ctrl+X` quitter) | `nano rapport.sh` |

---

## Les notions clés

- **Script :** un fichier de commandes exécutées dans l'ordre. Il faut un shebang (`#!/bin/bash`) et le droit `x` pour le lancer avec `./`.
- **Variable :** `jour="2026-12-29"`, sans espace autour du `=`, puis `$jour` pour la relire. Pour changer de date, je modifie une seule ligne.
- **Commentaire :** une ligne qui commence par `#` est ignorée (sauf le shebang, sur la première ligne).

---

## 🐛 Mes erreurs (et ce qu'elles m'ont appris)

1. **Un guillemet en trop** sur la ligne `echo` : « fin de fichier (EOF) prématurée ». Les guillemets vont par paires, et la ligne annoncée par bash n'est pas toujours la ligne fautive.
2. **Titre en double** (`Rapport du Rapport du`) : le script tournait, mais le résultat était faux. Il faut toujours relire la sortie.

---

## ✍️ En une phrase

Avec `grep` et un pipe, je trouve une réponse dans un log sans tout lire, et un script me permet de la redemander en une commande.

## ⏭️ Prochaine étape

- [ ] Déposer la preuve de mission du chapitre 3
- [ ] Passer le quiz du chapitre 3 (80 % minimum)
- [ ] Rendre l'exercice permissions avant le **10 janvier 2027, 23h59**
- [ ] Rendre l'exercice Nginx avant le **17 janvier 2027, 23h59**
