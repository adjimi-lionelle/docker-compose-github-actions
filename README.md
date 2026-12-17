# Déploiement d'une application React / Symfony avec Docker et CI/CD

## Auteur

**Lionelle ADJIMI ADAMOU** — M2 Ingénierie des Réseaux et des Systèmes, UVSQ · Cloud & DevOps

Conteneurisation et déploiement automatisé d'une application web composée d'un frontend **React**, d'un backend **Symfony (API REST)** et d'une base de données **MySQL** sur un serveur Linux.

Le projet repose sur **Docker Compose**, **GitHub Actions**, **GitHub Container Registry (GHCR)** et **Apache** en reverse proxy avec HTTPS via Let's Encrypt.

L'application est en production. Ce dépôt présente la partie DevOps : conteneurisation, automatisation du déploiement, sécurité et exploitation.

## Compétences mises en œuvre

| Compétence | Réalisations |
|---|---|
| Conteneurisation | Images Docker multi-stage, Docker Compose |
| CI/CD | GitHub Actions, publication sur GHCR, déploiement SSH |
| Infrastructure | Serveur Linux, Apache, HTTPS, volumes persistants |
| Sécurité | Gestion des secrets, clés JWT, accès réseau restreints |
| Exploitation | Diagnostic et résolution d'incidents en production |

## Architecture

- **Frontend :** React, servi par Nginx.
- **Backend :** Symfony 6.4, API Platform et PHP 8.3.
- **Base de données :** MySQL 8.4 avec volume persistant.
- **Reverse proxy :** Apache avec HTTPS Let's Encrypt.
- **Conteneurisation :** Docker et Docker Compose.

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
- Clés JWT montées en lecture seule dans le conteneur backend.
- Accès à MySQL non exposé directement sur Internet.
- Conteneurs accessibles uniquement via le reverse proxy Apache.
- Authentification SSH avec une clé dédiée au déploiement.
- API : lecture publique et opérations d'écriture protégées par JWT.
- Configuration du proxy de confiance pour la gestion du HTTPS côté Symfony.

## Problèmes rencontrés et solutions

| Problème | Solution |
|---|---|
| Le backend démarrait avant la fin de l'initialisation réseau de MySQL. | Adaptation du healthcheck avec `mysqladmin ping -h 127.0.0.1`. |
| Images bloquées par le navigateur à cause du contenu mixte HTTP/HTTPS. | Configuration des `trusted_proxies` Symfony et de l'en-tête `X-Forwarded-Proto` dans Apache. |
| Jeton administrateur exposé dans le JavaScript du frontend. | Suppression du jeton côté frontend et protection des opérations d'écriture par JWT. |

## Technologies

**Docker · Docker Compose · GitHub Actions · GHCR · Linux · Apache · Nginx · React · TypeScript · Symfony · PHP · MySQL · SSH · Let's Encrypt · Certbot**
