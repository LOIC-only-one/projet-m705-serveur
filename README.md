# Vidéothèque · back-end

Application de prêt de films entre membres : trois API Flask (authentification, utilisateurs, catalogue), MongoDB et un reverse proxy Caddy. Projet du module M705. Front-end : [projet-m705-client](https://github.com/LOIC-only-one/projet-m705-client).

## Architecture

```mermaid
flowchart LR
    NAV([Navigateur]) -->|HTTPS| CAD[Caddy]
    CAD -->|/| FR[front-index]
    CAD -->|/api/auth/*| AU[api-auth]
    CAD -->|/api/users*| US[api-user]
    CAD -->|/api/films, exemplaires, emprunts| CA[api-catalogue]
    AU --> DB[(MongoDB)]
    US --> DB
    CA --> DB
    CA -->|import des films| TMDB[(API TMDB)]
```

- Authentification JWT RS256 : seul `api-auth` signe, les autres services vérifient avec la clé publique. Access token 15 min, refresh token 7 j (rotation, révoqué au logout).
- Mots de passe hachés en Argon2, limitation de débit sur les routes d'authentification.
- Erreurs au format `{"error": {"code", "message"}}`, documentation OpenAPI sur `/api/auth/docs` et `/api/catalogue/docs`.

## API

| Service | Routes |
|---|---|
| `api-auth` | `POST /api/auth/register` · `login` · `refresh` · `logout` |
| `api-user` | `GET /api/users` (admin) · `GET/PATCH/DELETE /api/users/<id>` · `POST /api/users/<id>/password` |
| `api-catalogue` | `GET /api/films` · `GET /api/films/<tmdb_id>` · `GET/POST /api/exemplaires` · `DELETE /api/exemplaires/<id>` · `GET/POST /api/emprunts` · `POST /api/emprunts/<id>/prolongation` · `POST /api/emprunts/<id>/retour` |

Règles d'emprunt : pas son propre film, pas deux fois le même, 5 emprunts maximum, aucun nouvel emprunt en cas de retard, 14 jours prolongeables une fois de 7 jours.

## Lancer en local

Prérequis : Docker (avec Compose), `openssl`, et un jeton TMDB « API Read Access Token » (gratuit sur https://www.themoviedb.org/settings/api).

Les deux dépôts doivent être clonés côte à côte :

```bash
git clone https://github.com/LOIC-only-one/projet-m705-serveur.git
git clone https://github.com/LOIC-only-one/projet-m705-client.git
cd projet-m705-serveur
./secrets/generer.sh
printf 'Bearer <jeton TMDB>' > secrets/api-key.txt
docker compose -f compose.test.yml up -d --build
```

Application : http://localhost:8080 (compte admin : `admin@gmail.com` / `admin`). Au premier affichage du catalogue, les films sont importés depuis TMDB (quelques secondes).

Arrêt : `docker compose -f compose.test.yml down` (la base est en mémoire, elle repart à zéro).

Tests (même chose pour `api-user` et `api-catalogue`) :

```bash
docker compose -f compose.test.yml up -d db-test
cd api-auth && pip install -r requirements.txt pytest && python -m pytest
```

## Déploiement

Chaque push sur `main` construit les images (GitHub Actions → GHCR), déployées sur Docker Swarm via `stack.production.yml`.

---

Projet réalisé par [Loïc Maurer](https://github.com/LOIC-only-one) et [NTQQQQ](https://github.com/NTQQQQ). Sources : [source.md](source.md).
