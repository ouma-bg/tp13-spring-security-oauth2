# Spring Security: Google OAuth2

Academic lab: Google OAuth2 sign-in with Spring Security and a Thymeleaf profile page.

## What this project demonstrates

SecurityConfig integrates Google as the identity provider. The /profile and /api/user routes require authentication. Google OAuth client credentials and the callback http://localhost:8080/login/oauth2/code/google must be configured.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-security`
- `spring-boot-starter-oauth2-client`
- `spring-boot-starter-thymeleaf`
- `thymeleaf-extras-springsecurity6`
- `spring-boot-starter-test`
- `spring-security-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [tp13-spring-security-oauth2-main/pom.xml](tp13-spring-security-oauth2-main/pom.xml) | Build and dependency definitions |
| [tp13-spring-security-oauth2-main/src/main/java/](tp13-spring-security-oauth2-main/src/main/java/) | Application source |
| [tp13-spring-security-oauth2-main/src/main/resources/application.properties](tp13-spring-security-oauth2-main/src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd tp13-spring-security-oauth2-main
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from `tp13-spring-security-oauth2-main`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.

## Module documentation

The [original module guide](tp13-spring-security-oauth2-main/README.md) contains additional endpoints and configuration examples. Run its commands from the module directory shown above.
