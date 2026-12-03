# Plateforme d'offres d'emploi — Architecture Microservices

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Eureka%20%26%20Gateway-blue)
![Databases](https://img.shields.io/badge/Data-H2%20%7C%20MySQL-lightgrey)
![Maven](https://img.shields.io/badge/Build-Maven-red)

Application distribuée construite avec **Java 17** et **Spring Boot**. Elle sépare la gestion des candidats, des adresses, des offres d'emploi et des catégories en microservices indépendants, avec découverte de services Eureka et une passerelle Spring Cloud Gateway.

---

## Sommaire

- [Vue d'ensemble](#vue-densemble)
- [Architecture](#architecture)
- [Modules](#modules)
- [Modèles de données](#modèles-de-données)
- [API REST](#api-rest)
- [Prérequis](#prérequis)
- [Installation et démarrage](#installation-et-démarrage)
- [Accès aux applications](#accès-aux-applications)
- [Configuration](#configuration)
- [Tests](#tests)
- [Organisation du projet](#organisation-du-projet)
- [Limitations actuelles](#limitations-actuelles)

---

## Vue d'ensemble

Ce projet met en pratique les principaux concepts d'une architecture web distribuée :

- séparation des responsabilités en services indépendants ;
- découverte dynamique des services avec Eureka ;
- routage HTTP centralisé avec Spring Cloud Gateway ;
- persistance JPA avec deux technologies de base de données ;
- API REST documentées avec OpenAPI/Swagger ;
- validation des requêtes et réponses d'erreur normalisées ;
- tests d'intégration sur une base H2 autonome.

Chaque microservice possède son propre cycle de démarrage, sa configuration et sa base de données. Ils communiquent actuellement principalement par HTTP et Eureka.

---

## Architecture

```mermaid
flowchart LR
    Client["Client HTTP / Swagger / Navigateur"]
    Gateway["Gateway<br/>Spring Cloud Gateway<br/>Port 8087"]
    Eureka["Eureka Server<br/>Service Registry<br/>Port 8761"]
    Candidate["Candidat Microservice<br/>Candidats & Adresses<br/>Port 8081"]
    Job["Job Microservice<br/>Jobs & Catégories<br/>Port 8082"]
    H2[("H2<br/>Base candidat<br/>In-memory")]
    MySQL[("MySQL<br/>job_db")]

    Client --> Gateway
    Gateway --> Eureka
    Gateway -->|"lb://CANDIDAT"| Candidate

    Candidate --> Eureka
    Job --> Eureka

    Candidate --> H2
    Job --> MySQL

    Eureka -. registre .- Candidate
    Eureka -. registre .- Job
    Eureka -. registre .- Gateway
```

### Flux d'une requête

1. Le client appelle le gateway ou directement un microservice.
2. Gateway contacte Eureka pour résoudre le nom logique du service candidat.
3. Eureka fournit les instances disponibles grâce au load balancing `lb://`.
4. La requête est transférée au microservice correspondant.
5. Le microservice valide les données, exécute la logique métier et utilise JPA.
6. Une réponse HTTP ou une erreur au format `application/problem+json` est retournée.

---

## Modules

| Module | Nom Eureka | Port | Responsabilité | Base de données |
|---|---|---:|---|---|
| `Eureka` | `Eureka` | `8761` | Annuaire et découverte des services | Aucune |
| `Gateway` | `Gateway` | `8087` | Point d'entrée et routage HTTP | Aucune |
| `condidat` | `CANDIDAT` | `8081` | Candidats et adresses | H2 in-memory |
| `job` | `job` | `8082` | Offres d'emploi et catégories | MySQL |

### Eureka Server

Le serveur Eureka centralise l'enregistrement des services. Les microservices n'ont pas besoin de connaître une adresse IP fixe de chaque instance : ils utilisent plutôt le nom enregistré dans Eureka.

### Gateway

Spring Cloud Gateway est configuré avec un routage réactif WebFlux. Pour le moment, il expose uniquement les chemins candidats :

```text
/api/candidates/** -> lb://CANDIDAT
```

Les routes des adresses et du service job doivent être ajoutées si les services doivent être accessibles uniquement via le gateway.

### Microservice candidat

Ce service fournit une API complète pour :

- gérer les candidats ;
- gérer les adresses ;
- relier ou détacher une adresse ;
- créer une adresse lors de la création d'un candidat ;
- empêcher l'utilisation en double d'un même e-mail ;
- empêcher qu'une adresse soit affectée à plusieurs candidats.

Il utilise une base H2 en mémoire : les données sont recréées à chaque redémarrage.

### Microservice job

Ce service fournit une API complète pour :

- gérer les catégories ;
- gérer les offres d'emploi ;
- rechercher les offres par disponibilité ;
- rechercher les offres par catégorie ;
- ouvrir ou fermer une offre ;
- empêcher la suppression d'une catégorie encore utilisée.

Il utilise MySQL et Hibernate avec `spring.jpa.hibernate.ddl-auto=update`.

---

## Modèles de données

### Candidats et adresses

```mermaid
erDiagram
    CANDIDATE ||--o| ADDRESS : "possède"

    CANDIDATE {
        bigint id PK
        varchar firstname
        varchar lastname
        varchar email UK
        bigint address_id FK "unique"
    }

    ADDRESS {
        bigint id PK
        varchar street
        varchar house_number
        varchar zip_code
    }
```

- `Candidate.address` est le côté propriétaire de la relation.
- Chaque adresse ne peut être liée qu'à un seul candidat.
- Le lien peut être supprimé sans supprimer automatiquement l'adresse.
- La suppression d'un candidat peut supprimer l'adresse liée grâce à la cascade JPA.

### Jobs et catégories

```mermaid
erDiagram
    CATEGORY ||--o{ JOB : "contient"

    CATEGORY {
        bigint id PK
        varchar name UK
        varchar description
    }

    JOB {
        bigint id PK
        varchar name
        varchar description
        boolean available
        date date
        bigint category_id FK
    }
```

- Une catégorie contient plusieurs offres.
- Une offre appartient obligatoirement à une catégorie.
- Le nom d'une catégorie est unique sans tenir compte de la casse.
- Une catégorie ne peut pas être supprimée lorsqu'au moins une offre lui appartient.

---

## API REST

Toutes les erreurs métier sont exposées sous forme de **RFC 7807 Problem Details** :

```json
{
  "status": 404,
  "title": "Resource not found",
  "detail": "Job 999 not found"
}
```

Les validations produisent également une propriété supplémentaire `errors` contenant les erreurs champ par champ.

### Candidats

Base : `http://localhost:8081/api/candidates`

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/api/candidates` | Liste tous les candidats |
| `GET` | `/api/candidates/{id}` | Recherche un candidat |
| `POST` | `/api/candidates` | Crée un candidat |
| `PUT` | `/api/candidates/{id}` | Modifie un candidat |
| `DELETE` | `/api/candidates/{id}` | Supprime un candidat |
| `PUT` | `/api/candidates/{id}/address/{addressId}` | Affecte une adresse existante |
| `DELETE` | `/api/candidates/{id}/address` | Détache l'adresse |

Exemple de création :

```json
{
  "firstname": "Badia",
  "lastname": "Abouhdid",
  "email": "badia@example.com",
  "address": {
    "street": "Rue principale",
    "houseNumber": "12",
    "zipCode": "1000"
  }
}
```

### Adresses

Base : `http://localhost:8081/api/addresses`

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/api/addresses` | Liste toutes les adresses |
| `GET` | `/api/addresses/{id}` | Recherche une adresse |
| `POST` | `/api/addresses` | Crée une adresse |
| `PUT` | `/api/addresses/{id}` | Modifie une adresse |
| `DELETE` | `/api/addresses/{id}` | Supprime une adresse |

### Offres d'emploi

Base : `http://localhost:8082/api/jobs`

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/api/jobs` | Liste les offres |
| `GET` | `/api/jobs?available=true` | Filtre les offres ouvertes |
| `GET` | `/api/jobs?categoryId={id}` | Filtre par catégorie |
| `GET` | `/api/jobs/{id}` | Recherche une offre |
| `POST` | `/api/jobs` | Crée une offre |
| `PUT` | `/api/jobs/{id}` | Modifie une offre |
| `PATCH` | `/api/jobs/{id}/availability?available=false` | Ouvre ou ferme une offre |
| `DELETE` | `/api/jobs/{id}` | Supprime une offre |

Exemple de création :

```json
{
  "name": "Java Spring Boot Developer",
  "description": "Build distributed microservices with Spring Boot",
  "available": true,
  "date": "2026-09-28",
  "categoryId": 1
}
```

### Catégories

Base : `http://localhost:8082/api/categories`

| Méthode | Endpoint | Description |
|---|---|---|
| `GET` | `/api/categories` | Liste les catégories |
| `GET` | `/api/categories/{id}` | Recherche une catégorie |
| `GET` | `/api/categories/{id}/jobs` | Liste les offres d'une catégorie |
| `POST` | `/api/categories` | Crée une catégorie |
| `PUT` | `/api/categories/{id}` | Modifie une catégorie |
| `DELETE` | `/api/categories/{id}` | Supprime une catégorie |

---

## Prérequis

- Java JDK 17
- Maven Wrapper fourni dans chaque module
- MySQL 8.x ou compatible pour le service job
- Git
- Un terminal PowerShell sur Windows

Pour vérifier Java :

```powershell
java -version
```

---

## Installation et démarrage

Le dépôt ne contient pas de fichier Maven parent. Chaque service doit donc être démarré dans son propre terminal.

### 1. Démarrer MySQL

Le service job utilise :

```text
jdbc:mysql://localhost:3306/job_db
utilisateur: root
mot de passe: vide
```

Assurez-vous que MySQL écoute sur le port `3306`. Hibernate peut créer ou mettre à jour la base `job_db` et les tables automatiquement.

### 2. Démarrer Eureka

```powershell
cd Eureka
.\mvnw.cmd spring-boot:run
```

Attendez que Eureka soit disponible sur `http://localhost:8761`.

### 3. Démarrer le microservice candidat

```powershell
cd condidat
.\mvnw.cmd spring-boot:run
```

### 4. Démarrer le microservice job

```powershell
cd job
.\mvnw.cmd spring-boot:run
```

### 5. Démarrer la gateway

```powershell
cd Gateway
.\mvnw.cmd spring-boot:run
```

### Alternative : construire les services

Chaque module peut être compilé indépendamment :

```powershell
cd Eureka
.\mvnw.cmd clean package

cd ../condidat
.\mvnw.cmd clean package

cd ../job
.\mvnw.cmd clean package

cd ../Gateway
.\mvnw.cmd clean package
```

---

## Accès aux applications

| Ressource | URL |
|---|---|
| Eureka Dashboard | http://localhost:8761 |
| Candidat Swagger | http://localhost:8081/swagger-ui.html |
| Candidat OpenAPI | http://localhost:8081/v3/api-docs |
| Job Swagger | http://localhost:8082/swagger-ui.html |
| Job OpenAPI | http://localhost:8082/v3/api-docs |
| Gateway vers les candidats | http://localhost:8087/api/candidates |
| Console H2 du candidat | http://localhost:8081/h2-console |

Connexion H2 :

```text
JDBC URL: jdbc:h2:mem:candidatdb
Username: sa
Password: vide
```

---

## Configuration

### Eureka

[application.properties](Eureka/src/main/resources/application.properties)

```properties
spring.application.name=Eureka
server.port=8761
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

### Candidat

[application.properties](condidat/src/main/resources/application.properties)

```properties
spring.application.name=candidat
server.port=8081
spring.datasource.url=jdbc:h2:mem:candidatdb
eureka.client.service-url.defaultZone=http://localhost:8761/eureka
```

### Job

[application.properties](job/src/main/resources/application.properties)

```properties
spring.application.name=job
server.port=8082
spring.datasource.url=jdbc:mysql://localhost:3306/job_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=
eureka.client.service-url.defaultZone=http://localhost:8761/eureka
```

### Gateway

[application.properties](Gateway/src/main/resources/application.properties)

```properties
spring.application.name=Gateway
server.port=8087
eureka.client.service-url.defaultZone=http://localhost:8761/eureka
eureka.client.register-with-eureka=true
eureka.client.fetch-registry=true
```

---

## Tests

Le microservice job contient des tests d'intégration MockMvc. Ils utilisent une base H2 dédiée, donc MySQL n'est pas nécessaire pour exécuter les tests.

Depuis le module `job` :

```powershell
cd job
.\mvnw.cmd test
```

Les tests couvrent notamment :

- création et lecture d'une offre ;
- filtres disponibilité/catégorie ;
- mise à jour et fermeture d'une offre ;
- validation des requêtes ;
- ressources inexistantes ;
- noms de catégories dupliqués ;
- restriction de suppression des catégories utilisées ;
- exposition de la documentation OpenAPI.

Les tests génériques fournis par les autres modules peuvent être exécutés avec :

```powershell
.\mvnw.cmd test
```

---

## Organisation du projet

```text
ArchWebGit/
├── Eureka/
│   ├── src/main/java/com/awd/eureka/
│   ├── src/main/resources/
│   └── pom.xml
├── Gateway/
│   ├── src/main/java/com/awd/gateway/
│   ├── src/main/resources/
│   └── pom.xml
├── condidat/
│   ├── src/main/java/com/awd/condidat/
│   │   ├── controller/
│   │   ├── dto/
│   │   ├── entity/
│   │   ├── exception/
│   │   ├── mapper/
│   │   ├── repository/
│   │   └── service/
│   └── pom.xml
└── job/
    ├── src/main/java/com/awd/job/
    │   ├── config/
    │   ├── controller/
    │   ├── dto/
    │   ├── entity/
    │   ├── exception/
    │   ├── mapper/
    │   ├── repository/
    │   └── service/
    ├── src/test/
    └── pom.xml
```

Chaque microservice suit une architecture en couches :

```text
Controller -> Service -> Repository -> Entité JPA
     │           │
     └─ DTO ─────┘
```

- **Controller** : reçoit et valide les requêtes HTTP.
- **DTO** : transporte les données sans exposer directement les entités.
- **Mapper** : convertit les entités en DTO et inversement.
- **Service** : contient les règles métier et les transactions.
- **Repository** : fournit les opérations JPA.
- **Entity** : représente les tables et leurs relations.
- **Exception Handler** : transforme les exceptions en réponses HTTP normalisées.

---

## Limitations actuelles

- Aucun appel inter-service utilisant Feign, RestTemplate ou WebClient n'est encore implémenté.
- La gateway ne route pour l'instant que `/api/candidates/**`.
- Les adresses utilisent leur propre endpoint et ne sont pas accessibles via la gateway.
- Le service candidat utilise H2 en mémoire ; les données sont perdues au redémarrage.
- Il n'y a pas de fichier Maven racine permettant de compiler tous les modules avec une seule commande.
- Les versions Spring Boot, Spring Cloud et Eureka ne sont pas entièrement identiques dans tous les modules.
- Certains scripts ou ressources mentionnés dans des README internes peuvent ne pas exister dans l'arborescence courante.

---

## Statuts HTTP principaux

| Code | Signification |
|---:|---|
| `200` | Requête exécutée avec succès |
| `201` | Ressource créée |
| `204` | Ressource supprimée |
| `400` | Corps ou paramètre invalide |
| `404` | Ressource inexistante |
| `409` | Conflit métier ou contrainte d'unicité |
