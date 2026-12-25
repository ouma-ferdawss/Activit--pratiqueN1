# Micro-service de gestion de comptes bancaires

Activité Pratique N°1 : implémentation d'un micro-service avec Spring Boot.

Ce micro-service permet de créer, consulter, modifier et supprimer des comptes bancaires. Les mêmes données sont exposées de trois façons : un contrôleur REST, Spring Data REST et GraphQL.

## Technologies

| Technologie | Rôle |
|---|---|
| Java 17+ et Spring Boot 3.x | Socle de l'application |
| Spring Web | API REST |
| Spring Data JPA | Accès aux données |
| Spring Data REST | API générée depuis le repository, avec projections |
| Spring for GraphQL | API GraphQL |
| H2 | Base de données en mémoire |
| Lombok | Réduction du code répétitif |
| springdoc-openapi 2.8.13 | Documentation Swagger |

## Architecture

```mermaid
flowchart TD
    Client[Client : Postman, Swagger UI, GraphiQL]
    Client --> REST[Contrôleur REST]
    Client --> GQL[Contrôleur GraphQL]
    Client --> SDR[Spring Data REST]
    REST --> Service[Couche Service]
    GQL --> Service
    Service --> Mapper[Mapper DTO / entité]
    Service --> Repo[CompteRepository]
    SDR --> Repo
    Repo --> DB[(H2)]
```

### Structure du projet

```text
src/main
├── java/.../
│   ├── entities/       # Entité JPA Compte et projections
│   ├── enums/          # TypeCompte
│   ├── repositories/   # CompteRepository
│   ├── dto/            # Objets de requête et de réponse
│   ├── mappers/        # Conversion entité / DTO
│   ├── service/        # Logique métier
│   └── web/            # Contrôleurs REST et GraphQL
└── resources/
    ├── application.properties
    └── graphql/schema.graphqls
```

## Modèle de données

Entité `Compte` :

| Champ | Type | Description |
|---|---|---|
| `id` | `String` | Identifiant (UUID) |
| `dateCreation` | `Date` | Date de création |
| `solde` | `Double` | Solde du compte |
| `devise` | `String` | Devise, par exemple `MAD` |
| `type` | `TypeCompte` | `COURANT` ou `EPARGNE` |

## Installation et lancement

Prérequis : JDK 17 ou plus, et Git.

```bash
git clone https://github.com/<utilisateur>/<nom-du-repo>.git
cd <nom-du-repo>
./mvnw spring-boot:run
```

Sous Windows, utiliser `mvnw.cmd spring-boot:run`.

L'application démarre sur `http://localhost:8081`.

### Configuration

`src/main/resources/application.properties` :

```properties
spring.application.name=compte-service
server.port=8081
spring.datasource.url=jdbc:h2:mem:comptes-db
spring.h2.console.enabled=true
spring.graphql.graphiql.enabled=true
```

### Adresses utiles

| Outil | URL |
|---|---|
| Swagger UI | http://localhost:8081/swagger-ui/index.html |
| Spécification OpenAPI | http://localhost:8081/v3/api-docs |
| GraphiQL | http://localhost:8081/graphiql |
| Console H2 | http://localhost:8081/h2-console |

Pour la console H2, l'URL JDBC est `jdbc:h2:mem:comptes-db`, l'utilisateur `sa`, sans mot de passe.

## API REST

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/api/comptes` | Lister les comptes |
| `GET` | `/api/comptes/{id}` | Consulter un compte |
| `POST` | `/api/comptes` | Créer un compte |
| `PUT` | `/api/comptes/{id}` | Modifier un compte |
| `DELETE` | `/api/comptes/{id}` | Supprimer un compte |

Exemple de création :

```bash
curl -X POST http://localhost:8081/api/comptes \
  -H "Content-Type: application/json" \
  -d '{"solde": 5000, "devise": "MAD", "type": "COURANT"}'
```

## Spring Data REST et projections

Spring Data REST expose directement `CompteRepository` sous `/comptes`. Le préfixe `/api` du contrôleur évite tout conflit entre les deux API.

Une projection limite les champs renvoyés :

```java
@Projection(types = Compte.class, name = "p1")
public interface CompteProjection {
    String getId();
    TypeCompte getType();
    Double getSolde();
}
```

```bash
curl "http://localhost:8081/comptes?projection=p1"
```

## API GraphQL

Toutes les requêtes passent par `POST /graphql` et peuvent être testées dans GraphiQL.

Lister les comptes, en choisissant les champs :

```graphql
query {
  comptes {
    id
    solde
    type
  }
}
```

Consulter un compte :

```graphql
query {
  compteById(id: "<id-du-compte>") {
    solde
    devise
  }
}
```

Créer un compte :

```graphql
mutation {
  ajouterCompte(compte: { solde: 5000, devise: "MAD", type: "COURANT" }) {
    id
    dateCreation
  }
}
```

## Tests

- **Couche DAO** : des comptes de test sont insérés au démarrage par un `CommandLineRunner`, puis vérifiés dans la console H2.
- **API REST** : Postman ou Swagger UI.
- **API GraphQL** : GraphiQL.

Tests automatisés :

```bash
./mvnw test
```

## Travail demandé

1. Projet Spring Boot avec Web, Spring Data JPA, H2 et Lombok
2. Entité JPA `Compte`
3. Interface `CompteRepository` basée sur Spring Data
4. Test de la couche DAO
5. Web service RESTful de gestion des comptes
6. Test du micro-service avec Postman
7. Documentation Swagger
8. API Spring Data REST avec projections
9. DTOs et mappers
10. Couche service (métier)
11. Web service GraphQL

## Ressources

- [Vidéo : créer un micro-service de gestion de comptes](https://www.youtube.com/watch?v=2-qIoZcvhAw)
- [Vidéo : web service GraphQL](https://www.youtube.com/watch?v=FsdR09jlqaE)

## Auteur

**<Votre nom>**

Activité encadrée par Mohamed YOUSSFI.
