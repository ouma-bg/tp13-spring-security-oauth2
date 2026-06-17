# TP13 - Integration OAuth2 avec Spring Security

Objectif du TP13: integrer une authentification OAuth2 dans une application Spring Boot avec Spring Security.

Ce projet utilise Google OAuth2 comme fournisseur d'identite. Les identifiants OAuth2 ne sont pas publies dans GitHub: ils doivent etre fournis via variables d'environnement ou config locale.

## Technologies

- Java 17
- Spring Boot 3.3.0
- Spring Web
- Spring Security
- Spring OAuth2 Client
- Thymeleaf
- Maven

## Configuration OAuth2 Google

1. Creer un projet dans Google Cloud Console.
2. Activer OAuth consent screen.
3. Creer des credentials OAuth Client ID de type Web application.
4. Ajouter l'URI de redirection:

```text
http://localhost:8080/login/oauth2/code/google
```

5. Configurer les variables d'environnement:

```bash
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
```

Un exemple est disponible dans:

```text
src/main/resources/application.properties.example
```

## Lancer le projet

```bash
mvn clean spring-boot:run
```

Ouvrir ensuite:

```text
http://localhost:8080
```

## Endpoints

| Methode | URL | Acces |
| --- | --- | --- |
| GET | `/` | Public |
| GET | `/login` | Public |
| GET | `/oauth2/authorization/google` | Demarre le login Google |
| GET | `/profile` | Authentifie |
| GET | `/api/user` | Authentifie |
| POST | `/logout` | Authentifie |

## Verification

```bash
mvn clean test
```

## Screenshots

Les captures peuvent etre ajoutees apres le premier lancement local avec des credentials Google valides.
