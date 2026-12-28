# Phase 1 — Processus, services et logs

> Le socle du DevOps moderne : terminal, permissions, systemd, réseau Linux, SSH, scripting Bash

**Dates :** 24 et 28 décembre 2026
**Mission :** Lab 3 — traquer et arrêter un processus, vérifier un service et lire ses logs. Ensuite, atelier `journalctl` et exercice noté : diagnostiquer un service en panne.
**Statut :** ✅ Lab 3 terminé
✅ Atelier `journalctl` pratiqué
⏳ Exercice noté : livret rédigé, captures à ajouter ([`exercice-note-diagnostic-nginx.md`](../labs/phase-1-linux-systeme/exercice-note-diagnostic-nginx.md), à rendre le 17 janvier 2027)

---

## Ce que j'ai fait

### 24 décembre — Lab 3

1. **Processus :** j'ai lancé `yes > /dev/null &` et je l'ai trouvé avec `ps` et `top`.
2. **Arrêt :** je l'ai arrêté avec `kill`, avec la preuve avant/après (`ps -p <PID>`). J'ai vu la différence entre SIGTERM et SIGKILL.
3. **Service :** j'ai vérifié `cron` avec `systemctl status`.
4. **Logs :** j'ai lu les logs de `cron` avec `journalctl`, puis le journal général `syslog` avec `tail`.
5. **Rattrapage** sur `apache2` : `systemctl status`, puis `journalctl -u`.
6. **Entraînement au quiz :** 7,5/8.

### 28 décembre — révision, atelier et exercice noté

1. **Preuve refaite** avec `sleep 600` : `ps` avant/après, statut et logs de `cron`.
2. **Atelier `journalctl` :**
   - mon PC n'a pas de serveur SSH ;
   - sur Killercoda, j'ai tenté de me connecter avec un utilisateur inexistant et retrouvé la ligne `Invalid user` ;
   - j'ai repéré une connexion réussie (`Accepted password`) ;
   - j'ai relevé les erreurs du jour sur mon PC avec `journalctl -p err --since today`.
3. **Exercice noté :** sur Killercoda, j'ai installé Nginx, vérifié son état normal, je l'ai arrêté, diagnostiqué puis redémarré. Le service a été indisponible 12 min 38 s.

---

## Les commandes apprises

| Commande | Rôle |
|---|---|
| `commande &` | Lancer en arrière-plan |
| `ps aux \| grep <nom>` | Chercher un processus |
| `top` | Voir les processus en direct |
| `kill <PID>` | Demander à un processus de s'arrêter (SIGTERM) |
| `kill -9 <PID>` | Le forcer à s'arrêter (SIGKILL), en dernier recours |
| `systemctl status` | Voir l'état d'un service |
| `systemctl stop` / `start` | Arrêter / démarrer un service |
| `journalctl -u <service>` | Lire les logs d'un service |
| `journalctl -n 20 --no-pager` | Voir les 20 dernières lignes, sans lecteur de pages |
| `journalctl -xe` | Voir les derniers événements avec des explications |
| `journalctl --since "10 minutes ago"` | Filtrer par période |
| `journalctl -p err --since today` | Voir les erreurs du jour |
| `tail -f` | Suivre un fichier en direct (`Ctrl+C` pour quitter) |
| `ss -tlnp` | Voir les ports ouverts |
| `curl -I` | Vérifier qu'un serveur web répond |

---

## Les notions clés

- **Processus et service :** un processus est un programme en cours d'exécution, identifié par un PID. Un service tourne en arrière-plan et il est géré par systemd.
- **`Fini` et `Complété` :** `Fini` = le processus a terminé tout seul ; `Complété` = il a été arrêté par un signal.
- **`active` et `enabled` :** `active` = il tourne maintenant ; `enabled` = il démarrera tout seul avec la machine. Sur Killercoda, `ssh` était actif mais `disabled`, car `ssh.socket` le déclenche.
- **Droits sur les processus :** je peux arrêter les miens ; pour ceux d'un autre utilisateur, il faut être root.
- **Lire les logs sans `sudo` :** je le peux sur mon PC parce que je suis dans le groupe `adm`.
- **Quitter :** `Ctrl+C` pour `tail -f`, `q` pour le lecteur de pages.
- **Une ligne « error » n'est pas forcément une panne.**
- **Réflexe panne :** `systemctl status`, puis `journalctl -u`, puis corriger, redémarrer et vérifier.

---

## 🐛 Mes erreurs (et ce qu'elles m'ont appris)

1. **Croire que je pouvais arrêter `redis-server` sans `sudo`.** Il faut être le même utilisateur que le processus, ou root.
2. **Confondre `journalctl -u` et `syslog`.** Le premier montre un seul service, le second tout le système.
3. **Croire qu'on n'a jamais besoin de `sudo` pour lister un dossier.** Cela dépend de mes droits sur ce dossier (`/root` est fermé).
4. **`kill` arrivé trop tard.** Mon `sleep 600` s'était déjà terminé : « Aucun processus ayant ce numéro ».
5. **Port déjà occupé.** Sur mon PC, `apache2` utilise le port 80 : Nginx n'aurait pas pu démarrer. J'ai fait l'exercice sur Killercoda.

---

## 🔎 Découvert en lisant les logs

Un de mes conteneurs Docker (`232b16fbf8d6`) redémarrait en boucle sur mon PC. À examiner avec `docker ps -a` et `docker logs`.

---

## ✍️ En une phrase

Quand un service ne marche pas, je regarde d'abord son état, puis ses logs, avant d'agir.

## ❓ Ce qui a été difficile

Savoir quelle commande de logs utiliser, et repérer les lignes importantes parmi tous les messages.

## ⏭️ Prochaine étape

- [ ] Ajouter les captures au livret Nginx
- [ ] Rendre l'exercice noté avant le **17 janvier 2027, 23h59**
- [ ] Passer le vrai quiz du chapitre
- [ ] Ajouter le Lab 3 dans le README de la phase 1
- [ ] Examiner le conteneur Docker qui redémarre
