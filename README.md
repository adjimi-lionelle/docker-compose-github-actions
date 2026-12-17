# Déploiement d'une application React / Symfony avec Docker et CI/CD

## Auteur

**Lionelle ADJIMI ADAMOU** — M2 Ingénierie des Réseaux et des Systèmes, UVSQ · Cloud & DevOps

Conteneurisation et déploiement automatisé d'une application web composée d'un frontend **React**, d'un backend **Symfony (API REST)** et d'une base de données **MySQL** sur un serveur Linux.

Le projet repose sur **Docker Compose**, **GitHub Actions**, **GitHub Container Registry (GHCR)** et **Apache** en reverse proxy avec HTTPS via Let's Encrypt.

L'application est en production. Ce dépôt présente la partie DevOps : conteneurisation, automatisation du déploiement, sécurité et exploitation.


## Architecture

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

Les conteneurs sont accessibles uniquement en local sur le serveur (`127.0.0.1`). Apache assure l'accès depuis Internet.

## CI/CD

À chaque push sur la branche `main`, GitHub Actions :

1. Construit les images Docker du frontend et du backend.
2. Publie les images sur GitHub Container Registry (GHCR).
3. Se connecte au serveur Linux via SSH.
4. Récupère les nouvelles images et redémarre les services avec Docker Compose.

Les images sont identifiées par le SHA du commit pour assurer la traçabilité des versions et faciliter un retour à une version précédente.

## Sécurité

- Secrets et fichiers sensibles exclus du dépôt Git.
- API : lecture publique et opérations d'écriture protégées par JWT.
- Configuration des proxys de confiance Symfony pour assurer la prise en charge du HTTPS derrière Apache.

## Problèmes rencontrés et solutions

| Problème | Solution |
|---|---|
| Le backend démarrait avant la fin de l'initialisation réseau de MySQL. | Adaptation du healthcheck avec `mysqladmin ping -h 127.0.0.1`. |
| Images bloquées par le navigateur à cause du contenu mixte HTTP/HTTPS. | Configuration des `trusted_proxies` Symfony et de l'en-tête `X-Forwarded-Proto` dans Apache. |
| Jeton administrateur exposé dans le JavaScript du frontend. | Suppression du jeton côté frontend et protection des opérations d'écriture par JWT. |

## Technologies

**Docker · Docker Compose · GitHub Actions · GHCR · Linux · Apache · Nginx · React · TypeScript · Symfony · PHP · MySQL · SSH · Let's Encrypt · Certbot**
