# SmartEvent Backend — API Spring Boot

> API REST (Spring Boot 3.5, Java 17) pour l'application Android SmartEvent : inscription/connexion, rôles (étudiant, enseignant, admin) et gestion d'événements, avec authentification JWT.

## Technologies

- Java 17
- Spring Boot 3.5.7 (Web, Data JPA, Security)
- JWT (jjwt 0.12.6)
- H2 (développement) / MySQL (profil `mysql`)
- Gradle (Kotlin DSL)

## Installation

1. Installer JDK 17.
2. Copier la configuration d'exemple et renseigner **vos propres** valeurs (secret JWT long et aléatoire, mot de passe BD) :
```bash
copy src\main\resources\application.properties.example src\main\resources\application.properties
copy src\main\resources\application-mysql.properties.example src\main\resources\application-mysql.properties   # optionnel (MySQL)
```
3. (Optionnel MySQL) Exécuter `database/schema.sql` puis activer le profil `mysql`.

## Lancement

```bash
gradlew.bat bootRun
# API disponible sur http://localhost:8081
```
Collection Postman : `postman/SMART_EVENT.postman_collection.json`.

## Notes

- Les fichiers `application*.properties` sont ignorés par Git (secrets) ; seuls les `.example` sont versionnés.

## Auteur

**Omar Kochtane** — ISET Kélibia
