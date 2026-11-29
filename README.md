# Déploiement d'une application React / Symfony avec Docker et CI/CD

Conteneurisation et déploiement automatisé d'un site web (front **React**, back **Symfony** exposant une API, base **MySQL**) sur un serveur Linux, avec un pipeline **GitHub Actions**, un registre d'images **GHCR**, un reverse proxy **Apache** et le **HTTPS** de Let's Encrypt.

L'application est en production. Ce dépôt contient la partie **DevOps** : conteneurs, pipeline, déploiement, sécurité et exploitation.

## Ce que ce projet démontre

| Compétence | Mise en œuvre |
|------------|---------------|
| Conteneurisation | Images Docker multi-stage pour le front et le back, orchestration avec Docker Compose |
| CI/CD | Pipeline GitHub Actions : build, publication des images, déploiement par SSH |
| Infrastructure | Serveur Linux, Apache en reverse proxy, HTTPS (Certbot), volumes persistants |
| Sécurité | Aucun secret dans le dépôt, clés JWT montées en lecture seule, API publique en lecture seule, clé SSH dédiée au déploiement |
| Dépannage | Diagnostic de problèmes réels de production (voir la section 8) |

## 1. Architecture

```
                         Internet
                            │  HTTPS (Let's Encrypt)
                            ▼
                  ┌───────────────────┐
                  │  Apache           │  reverse proxy sur le serveur
                  └───┬───────────┬───┘
         /api /admin  │           │  tout le reste
      /uploads /media │           │
                      ▼           ▼
            ┌──────────────┐  ┌──────────────┐
            │  backend     │  │  frontend    │
            │  Symfony 6.4 │  │  React (Vite)│
            │  PHP 8.3     │  │  servi par   │
            │  Apache      │  │  nginx       │
            └──────┬───────┘  └──────────────┘
                   │
                   ▼
            ┌──────────────┐
            │  db          │
            │  MySQL 8.4   │  volume persistant
            └──────────────┘
```

Les conteneurs n'écoutent que sur `127.0.0.1` : seul le reverse proxy est exposé à Internet.

| Service | Image | Rôle |
|---------|-------|------|
| `frontend` | `ghcr.io/<compte>/ibai-frontend` | Site public (React) |
| `backend` | `ghcr.io/<compte>/ibai-backend` | API REST (API Platform) et administration |
| `db` | `mysql:8.4` | Base de données |

Trois volumes conservent l'état entre les déploiements : `db_data` (base), `uploads` (fichiers envoyés par les administrateurs) et `media_cache` (miniatures générées).

## 2. Pipeline CI/CD

À chaque `git push` sur `main` :

```
 push ──► GitHub Actions
            │
            ├─ job build-push
            │     1. construit l'image du back
            │     2. construit l'image du front (URLs de l'API passées en build-args)
            │     3. publie les deux images sur GHCR
            │        tags : SHA du commit + latest
            │
            └─ job deploy (si build-push réussit)
                  connexion SSH au serveur
                  docker compose pull
                  docker compose up -d
```

- **Traçabilité** : chaque image est taguée avec le SHA du commit, ce qui permet de retrouver la version en production et de revenir en arrière en redéployant un tag précédent.
- **Aucun secret dans le workflow** : l'authentification à GHCR utilise le `GITHUB_TOKEN` fourni par GitHub, et la connexion au serveur passe par trois secrets du dépôt (`VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`), avec une clé SSH créée uniquement pour le déploiement.
- **URLs du front** : les variables `VITE_*` sont intégrées au JavaScript au moment du build. Elles sont fournies par des *variables* GitHub (non sensibles) et passées en `build-args`.

## 3. Stack technique

- **Front** : React 18, TypeScript, Vite, Bootstrap
- **Back** : Symfony 6.4, API Platform, Doctrine ORM, EasyAdmin, LexikJWT, Vich Uploader, Liip Imagine, Webpack Encore
- **Infra** : Docker, Docker Compose, MySQL 8.4, nginx, Apache, Certbot
- **CI/CD** : GitHub Actions, GitHub Container Registry (GHCR)

## 4. Structure du dépôt

```
.
├── .github/workflows/ci.yml   # pipeline CI/CD
├── compose.yaml               # développement local (build des images, ports ouverts)
├── compose_prod.yaml          # production (images GHCR, ports liés à 127.0.0.1)
├── .env.example               # variables attendues, sans valeur
├── ibai-frontend/             # React : Dockerfile, nginx.conf
└── site_ibai/                 # Symfony : Dockerfile, code de l'API
```

## 5. Lancer le projet en local

**Prérequis** : Docker et Docker Compose v2.

```bash
git clone https://github.com/<votre-compte>/docker-compose-github-actions.git
cd docker-compose-github-actions

# 1. Variables d'environnement
cp .env.example .env
# remplir .env, par exemple :
#   openssl rand -hex 16   -> DB_PASSWORD et DB_ROOT_PASSWORD
#   openssl rand -hex 32   -> APP_SECRET

# 2. Clés JWT
mkdir -p secrets/jwt
export JWT_PASSPHRASE=$(openssl rand -hex 16)   # à reporter dans .env
openssl genpkey -out secrets/jwt/private.pem -aes256 -pass env:JWT_PASSPHRASE \
  -algorithm rsa -pkeyopt rsa_keygen_bits:4096
openssl pkey -in secrets/jwt/private.pem -passin env:JWT_PASSPHRASE \
  -out secrets/jwt/public.pem -pubout

# 3. Démarrage
docker compose up -d --build
docker compose ps
```

| Adresse | Contenu |
|---------|---------|
| http://localhost:8080 | Site (front) |
| http://localhost:8000/api | API |
| http://localhost:8000/admin | Administration |

> Le jeu de données d'origine n'est pas publié (contenu de l'établissement). Le `compose.yaml` de développement monte un dump SQL d'initialisation à fournir soi-même dans `site_ibai/`. Sans lui, retirer la ligne de volume correspondante et créer le schéma avec Doctrine.

## 6. Déploiement en production

Le serveur contient un dossier `/opt/ibai` avec trois éléments : `compose.yaml` (une copie de `compose_prod.yaml`), un fichier `.env` (secrets, jamais versionné) et `secrets/jwt/` (clés JWT).

**Préparation du serveur (une fois)**

1. Se connecter au registre : `docker login ghcr.io` avec un token en lecture seule (`read:packages`).
2. Importer la base de données initiale dans le conteneur `db`.
3. Configurer Apache en reverse proxy (extrait) :

```apache
ProxyPreserveHost On
RequestHeader set X-Forwarded-Proto "https"
ProxyPass /.well-known !

# Back-end Symfony
ProxyPass /api     http://127.0.0.1:8000/api
ProxyPass /admin   http://127.0.0.1:8000/admin
ProxyPass /uploads http://127.0.0.1:8000/uploads
ProxyPass /media   http://127.0.0.1:8000/media

# Front React
ProxyPass / http://127.0.0.1:8080/
```

4. Activer le HTTPS : `certbot --apache -d <domaine>` (renouvellement automatique).

**Déploiements suivants** : automatiques à chaque push sur `main`.

## 7. Sécurité

- **Aucun secret versionné** : `.env` et `secrets/` sont ignorés par Git ; seul `.env.example` (sans valeur) est publié. Les mots de passe sont générés aléatoirement.
- **Clés JWT** montées en lecture seule dans le conteneur, jamais copiées dans l'image.
- **API** : les routes de lecture (`GET`) sont publiques ; les écritures (`POST`, `PATCH`, `DELETE`) exigent un jeton JWT. Le front ne contient aucun jeton : un jeton de ce type serait visible dans le JavaScript du navigateur.
- **Surface d'attaque réduite** : les conteneurs sont liés à `127.0.0.1`, la base n'est pas exposée.
- **Déploiement** : clé SSH dédiée, distincte des clés personnelles, stockée dans les secrets du dépôt.
- **Proxy de confiance** : le back accepte les en-têtes `X-Forwarded-*` uniquement du proxy, pour générer des adresses en HTTPS.

## 8. Problèmes rencontrés et solutions

Ces points viennent de la mise en production réelle du projet.

| Problème | Cause | Solution |
|----------|-------|----------|
| Le build du front échoue sous Linux (module introuvable) | Une casse différente entre l'import et le nom du fichier : Windows et macOS l'ignorent, pas Linux | Corriger la casse des imports |
| `composer install` refuse le fichier de verrouillage | L'image `composer` embarque une version de PHP plus récente que celle exigée par une dépendance | Option `--ignore-platform-reqs` dans l'étape de téléchargement ; le code s'exécute dans l'image finale en PHP 8.3 |
| Le back démarre avant que la base ait fini son import | Le healthcheck MySQL réussit via le socket local, avant l'ouverture du réseau | `mysqladmin ping -h 127.0.0.1` : le test ne passe qu'après le démarrage réel du serveur |
| Le build du back échoue dans le pipeline mais pas en local | Une règle `.gitignore` trop large excluait le fichier `.env` de Symfony, présent seulement sur la machine locale | Règle limitée à la racine (`/.env`) et `.env` versionné avec des valeurs factices |
| Le front appelle l'API sur `localhost` en production | Les variables `VITE_*` sont figées au moment du build | Passage des URLs en `build-args`, depuis des variables GitHub |
| Les images du site sont bloquées par le navigateur | Symfony ignorait qu'il était derrière un proxy HTTPS et générait des adresses en `http://` (contenu mixte) | Configuration de `trusted_proxies` et en-tête `X-Forwarded-Proto` d'Apache |
| Les miniatures disparaissent à chaque déploiement | Le cache d'images était dans le conteneur, recréé à chaque mise à jour, avec des droits insuffisants | Volume `media_cache` et droits du dossier fixés dans le Dockerfile |
| Un jeton d'administrateur était intégré au JavaScript du front | Les variables `VITE_*` sont lisibles par tout visiteur | Routes de lecture rendues publiques, jeton supprimé, clés JWT régénérées |
| Le déploiement expire pendant le téléchargement des images | Un débit faible entre le serveur et le registre | Téléchargement manuel des images, images allégées avec un `.dockerignore`, délai et nouvelles tentatives dans le job `deploy` |

## 9. Limites et prochaines étapes

- **Migrations de base de données** : pas encore appliquées automatiquement par le pipeline. Prévu : sauvegarde de la base, puis `doctrine:migrations:migrate` à chaque déploiement.
- **Sauvegardes** : planifier une sauvegarde régulière de la base et du volume des fichiers envoyés.
- **Supervision** : ajouter des alertes et des journaux centralisés.
- **Tests dans le pipeline** : exécuter les tests et un scan des images avant le déploiement.
- **Orchestration** : pour une charge plus élevée ou plusieurs services, une migration vers un service managé ou Kubernetes serait envisagée ; Docker Compose reste adapté à l'échelle actuelle.

## Auteure

**Lionelle ADJIMI ADAMOU**, ingénieure DevOps / Cloud
