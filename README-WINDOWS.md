# Lancer le projet sous Windows

Le projet a été préparé sur Mac. Les fichiers Docker (`docker-compose.yml`, `Dockerfile`)
fonctionnent tels quels sous Windows. Seules quelques **commandes** et **scripts** diffèrent.

## 0. Prérequis

- **Docker Desktop** (moteur WSL 2 activé), lancé avant toute commande.
- **Git for Windows** (fournit *Git Bash*, nécessaire pour les scripts `.sh`).
- Pour lancer les deux applis Spring Boot hors Docker : **JDK 17** et **Maven 3.9**.

## 1. Démarrer Keycloak (PowerShell)

```powershell
cd C:\chemin\vers\Demo-AppSec-Auth-Moderne\demo
docker compose up -d --build
docker compose ps
```

Keycloak : http://localhost:8080 (admin / admin) — Mailpit : http://localhost:8025

## 2. Créer l'identité machine (Git Bash, pas PowerShell)

```bash
cd /c/chemin/vers/Demo-AppSec-Auth-Moderne
./demo/keycloak/apply-m2m.sh
```

Note le secret affiché pour `app-m2m`.

## 3. Lancer les applis Spring Boot (PowerShell)

Sur Mac : `export VAR='...'`. Sous PowerShell : `$env:VAR='...'`.

Fenêtre 1 :
```powershell
$env:M2M_CLIENT_SECRET='<secret app-m2m>'
$env:KEYCLOAK_CLIENT_SECRET='<secret app-springboot>'
cd demo\service-springboot-rest
mvn spring-boot:run
```

Fenêtre 2 (redéfinir les variables, elles ne passent pas d'une fenêtre à l'autre) :
```powershell
$env:M2M_CLIENT_SECRET='<secret app-m2m>'
$env:KEYCLOAK_CLIENT_SECRET='<secret app-springboot>'
cd demo\app-springboot
mvn spring-boot:run
```

## 4. Outils CI (Jenkins + SonarQube) — facultatif

SonarQube a besoin d'un réglage système sous WSL 2 (à refaire après chaque redémarrage du PC) :
```powershell
wsl -d docker-desktop sysctl -w vm.max_map_count=262144
```
Puis :
```powershell
docker compose -f ci/docker-compose-ci-tools.yml up -d --build
```

## Équivalences de commandes Mac → Windows

| Mac (runbooks)                           | Windows (PowerShell)                        |
|------------------------------------------|---------------------------------------------|
| `cd "/Users/bichri/Documents/..."`       | `cd C:\ton\dossier\Demo-AppSec-Auth-Moderne` |
| `export VAR='x'`                         | `$env:VAR='x'`                              |
| `lsof -i :9090`                          | `netstat -ano \| findstr :9090`             |
| `./script.sh`                            | à lancer dans **Git Bash**                  |
| `cmd1 && cmd2`                           | `cmd1; cmd2`                                |

## Problèmes fréquents

| Erreur | Solution |
|---|---|
| `/usr/bin/env: 'bash\r': No such file or directory` | Fins de ligne Windows dans le script. Déjà corrigé ici ; si ça revient : `git config --global core.autocrlf input` puis re-cloner. |
| `C:/Program Files/Git/opt/keycloak/...: no such file` | Lancer le script avec `MSYS_NO_PATHCONV=1` (déjà ajouté dans `apply-m2m.sh`). |
| `port is already allocated` | Un autre programme utilise le port : `netstat -ano \| findstr :8080`, puis fermer le programme. |
| SonarQube redémarre en boucle | Refaire la commande `vm.max_map_count` de l'étape 4. |
