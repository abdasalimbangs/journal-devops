# Exercice noté : diagnostiquer un service en panne

**À rendre :** dimanche 17 janvier 2027, 23h59

### 📋 Énoncé

Sur le playground Ubuntu de Killercoda (on y est `root`, donc sans `sudo`), installer Nginx, l'arrêter volontairement, puis mener un diagnostic complet : `systemctl status`, lecture des logs (`journalctl`), identification de la cause, redémarrage. Documenter chaque étape comme un livret d'exploitation.

**Livrable :** livret d'exploitation (étapes + commandes + captures).

---

## 1. Contexte

J'ai réalisé cet exercice sur le playground Ubuntu de Killercoda, en `root`. Le service étudié est Nginx, un serveur web : il envoie des pages à ceux qui les demandent. Ce livret explique comment constater qu'il est en panne, trouver la cause et le remettre en marche.

## 2. Installation

```bash
apt update
apt install -y nginx
```

`apt update` met à jour la liste des logiciels disponibles. `apt install -y nginx` installe Nginx, et `-y` répond « oui » automatiquement.

📷 _Capture : installation_

## 3. État normal (avant la panne)

```bash
systemctl status nginx --no-pager
curl -I http://localhost
```

```
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-28 15:44:26 UTC; 1min 52s ago
   Main PID: 9309 (nginx)

HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
```

`active (running)` : le service tourne en ce moment. `enabled` : il démarrera tout seul au prochain démarrage de la machine. `200 OK` : le serveur répond correctement à la demande de page.

📷 _Capture : état normal_

## 4. La panne

```bash
systemctl stop nginx
curl -I http://localhost
```

```
curl: (7) Failed to connect to localhost port 80 after 0 ms: Couldn't connect to server
```

Le site ne répond plus : la connexion au port 80 est impossible, car plus aucun programme n'écoute sur ce port. Un visiteur verrait une erreur de connexion dans son navigateur.

📷 _Capture : panne_

## 5. Diagnostic

### 5.1 État du service

```bash
systemctl status nginx --no-pager
```

```
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: inactive (dead) since Mon 2026-12-28 15:49:46 UTC; 27s ago
   Main PID: 9309 (code=exited, status=0/SUCCESS)
```

`inactive (dead)` : le service est arrêté depuis 15:49:46. Il reste `enabled`, il redémarrerait donc avec la machine. `status=0/SUCCESS` indique que le processus s'est terminé proprement, sans erreur.

📷 _Capture : status pendant la panne_

### 5.2 Les logs

```bash
journalctl -u nginx -n 20 --no-pager
history | grep "systemctl stop"
```

```
Dec 28 15:44:26 ubuntu systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
Dec 28 15:49:46 ubuntu systemd[1]: Stopping nginx.service - A high performance web server and a reverse proxy server...
Dec 28 15:49:46 ubuntu systemd[1]: nginx.service: Deactivated successfully.
Dec 28 15:49:46 ubuntu systemd[1]: Stopped nginx.service - A high performance web server and a reverse proxy server.

    6  systemctl stop nginx
```

`-u nginx` n'affiche que les logs du service Nginx. Les lignes importantes sont `Stopping`, `Deactivated successfully` et `Stopped` à 15:49:46. `history` montre la commande d'arrêt qui a été tapée dans le terminal.

📷 _Capture : logs_

## 6. Cause

Ce n'est pas un plantage mais un **arrêt volontaire**. Le service a été arrêté à 15:49:46 (UTC) avec `systemctl stop nginx`. Preuves : les logs indiquent `Deactivated successfully` sans aucune erreur, et la commande apparaît dans l'historique du terminal.

## 7. Réparation et vérification

```bash
systemctl start nginx
systemctl status nginx --no-pager
curl -I http://localhost
journalctl -u nginx -n 5 --no-pager
```

```
     Active: active (running) since Mon 2026-12-28 16:02:24 UTC; 28s ago
   Main PID: 34236 (nginx)

HTTP/1.1 200 OK

Dec 28 16:02:24 ubuntu systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
```

Le service est de nouveau `active (running)`, avec un nouveau PID (34236 au lieu de 9309). `curl` renvoie `200 OK` et les logs montrent `Started` à 16:02:24. Le service a été indisponible 12 minutes et 38 secondes.

📷 _Capture : après réparation_

## 8. Réflexe à retenir

1. `systemctl status nginx` : le service tourne-t-il, et sinon depuis quand ?
2. `journalctl -u nginx -n 20 --no-pager` : pourquoi s'est-il arrêté ?
3. Corriger la cause, puis `systemctl start nginx`.
4. Vérifier avec `systemctl status` et `curl -I http://localhost`.

On commence par regarder avant d'agir : redémarrer tout de suite, sans lire les logs, risque de laisser la cause en place et la panne reviendrait.
