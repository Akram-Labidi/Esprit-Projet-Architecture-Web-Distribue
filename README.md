# Architecture du projet

Ce projet est une application distribuée composée de quatre composants Spring Boot :

1. un serveur Eureka ;
2. une passerelle API ;
3. un microservice candidat ;
4. un microservice offres d'emploi.

```mermaid
flowchart LR
    Client["💻 Client<br/>Navigateur / Swagger / HTTP"]

    subgraph Infrastructure["Infrastructure Spring Cloud"]
        Eureka["🔍 Eureka Server<br/>Découverte des services<br/>Port 8761"]
        Gateway["🚪 API Gateway<br/>Spring Cloud Gateway<br/>Port 8087"]
    end

    subgraph Candidat["Microservice Candidat"]
        CandidateAPI["📋 API Candidats<br/>/api/candidates"]
        AddressAPI["🏠 API Adresses<br/>/api/addresses"]
        CandidateLogic["Services & Règles métier"]
        CandidateDB[("🗄️ H2 In-memory<br/>candidatdb")]
    end

    subgraph Emploi["Microservice Job"]
        JobAPI["💼 API Jobs<br/>/api/jobs"]
        CategoryAPI["🏷️ API Catégories<br/>/api/categories"]
        JobLogic["Services & Règles métier"]
        JobDB[("🗄️ MySQL<br/>job_db")]
    end

    Client -->|"HTTP"| Gateway
    Client -.->|"Accès direct possible"| CandidateAPI
    Client -.->|"Accès direct possible"| JobAPI

    Gateway -->|"1. Résout CANDIDAT"| Eureka
    Gateway -->|"2. Route lb://CANDIDAT<br/>/api/candidates/**"| CandidateAPI

    CandidateAPI --> CandidateLogic
    AddressAPI --> CandidateLogic
    CandidateLogic --> CandidateDB

    JobAPI --> JobLogic
    CategoryAPI --> JobLogic
    JobLogic --> JobDB

    CandidateAPI -.->|"S'enregistre auprès d'Eureka"| Eureka
    JobAPI -.->|"S'enregistre auprès d'Eureka"| Eureka
    Gateway -.->|"Consulte Eureka"| Eureka
```

---

## Explication du dessin

### 1. Eureka Server

**Rôle : annuaire des microservices**

Eureka fonctionne comme un annuaire dynamique. Chaque service démarre, s'identifie et s'enregistre auprès d'Eureka.

Il permet notamment :

- de remplacer les adresses IP fixes par des noms de services ;
- de connaître les instances disponibles ;
- d'éviter qu'une passerelle ou un autre service utilise une adresse obsolète ;
- de préparer le système à l'équilibrage de charge.

Dans ce projet, Eureka utilise le port **8761**.

---

### 2. API Gateway

**Rôle : point d'entrée unique**

Spring Cloud Gateway reçoit les requêtes HTTP des clients et les redirige vers les microservices.

Actuellement, elle possède une seule route configurée :

```text
/api/candidates/**  --->  lb://CANDIDAT
```

`lb://CANDIDAT` signifie :

1. demander à Eureka les instances enregistrées sous le nom `CANDIDAT` ;
2. sélectionner une instance disponible ;
3. transmettre la requête à cette instance.

La gateway fonctionne sur le port **8087**.

> Le routage est actuellement limité aux candidats. Les endpoints `/api/addresses`, `/api/jobs` et `/api/categories` restent accessibles directement sur leurs microservices.

---

### 3. Microservice Candidat

**Rôle : gestion des candidats et des adresses**

Ce microservice utilise le port **8081**.

```text
API Candidat
    ├── /api/candidates
    │     ├── liste et recherche
    │     ├── création
    │     ├── modification
    │     ├── suppression
    │     └── affectation d'une adresse
    │
    └── /api/addresses
          ├── liste et recherche
          ├── création
          ├── modification
          └── suppression
```

La relation principale est :

```mermaid
erDiagram
    CANDIDATE ||--o| ADDRESS : "possède"

    CANDIDATE {
        bigint id PK
        varchar firstname
        varchar lastname
        varchar email UK
        bigint address_id FK
    }

    ADDRESS {
        bigint id PK
        varchar street
        varchar house_number
        varchar zip_code
    }
```

- Un candidat peut avoir une adresse.
- Une adresse ne peut appartenir qu'à un candidat.
- L'adresse peut être détachée sans être supprimée.

Ce service utilise une base **H2 en mémoire**, dont les données sont perdues après redémarrage.

---

### 4. Microservice Job

**Rôle : gestion des offres d'emploi et des catégories**

Ce microservice utilise le port **8082**.

```text
API Job
    ├── /api/jobs
    │     ├── liste
    │     ├── filtres
    │     ├── création
    │     ├── modification
    │     ├── ouverture ou fermeture
    │     └── suppression
    │
    └── /api/categories
          ├── liste
          ├── création
          ├── modification
          ├── suppression
          └── recherche des offres associées
```

La relation principale est :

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

- Une catégorie contient plusieurs offres d'emploi.
- Chaque offre appartient obligatoirement à une catégorie.
- Une catégorie ne peut pas être supprimée tant qu'elle possède une offre.

Ce service utilise **MySQL** avec la base `job_db`.

---

## Parcours d'une requête

```mermaid
sequenceDiagram
    actor Client
    participant Gateway as API Gateway :8087
    participant Eureka as Eureka :8761
    participant Candidate as Candidat :8081
    participant H2 as Base H2

    Client->>Gateway: GET /api/candidates
    Gateway->>Eureka: Chercher CANDIDAT
    Eureka-->>Gateway: Adresse de l'instance candidat
    Gateway->>Candidate: GET /api/candidates
    Candidate->>H2: Requête JPA
    H2-->>Candidate: Liste des candidats
    Candidate-->>Gateway: Réponse HTTP JSON
    Gateway-->>Client: Réponse HTTP JSON
```

Le routeur ne transmet pas seulement le chemin. Il utilise Eureka pour trouver dynamiquement où se trouve le service demandé.

---

## Organisation interne d'un microservice

Chaque microservice applique une architecture en couches :

```mermaid
flowchart TD
    HTTP["Requête HTTP"]
    Controller["Controller<br/>Endpoints REST"]
    DTO["DTO<br/>Entrées / sorties"]
    Service["Service<br/>Règles métier"]
    Repository["Repository<br/>Spring Data JPA"]
    Entity["Entité JPA"]
    DB["Base de données"]

    HTTP --> Controller
    Controller --> DTO
    DTO --> Service
    Service --> Repository
    Repository --> Entity
    Entity --> DB
```

| Couche | Responsabilité |
|---|---|
| Controller | Recevoir la requête HTTP et appeler le service |
| DTO | Définir les données acceptées ou retournées |
| Service | Appliquer les règles métier |
| Repository | Accéder aux données avec JPA |
| Entity | Représenter les tables et les relations |
| Exception Handler | Retourner les erreurs sous forme JSON normalisée |

---

## Ports utilisés

| Composant | Port |
|---|---:|
| Eureka | 8761 |
| API Gateway | 8087 |
| Microservice Candidat | 8081 |
| Microservice Job | 8082 |

---

## Vue globale

```text
                        ┌────────────────────┐
                        │  Eureka Server     │
                        │  Service Registry  │
                        │      :8761         │
                        └─────────┬──────────┘
                                  │
                         enregistrement
                         découverte
                                  │
┌─────────┐              ┌─────────▼──────────┐
│ Client  │ ─── HTTP ──> │    API Gateway     │
└─────────┘              │       :8087        │
                         └───┬──────────┬─────┘
                             │          │
                    candidats│          │jobs
                             ▼          ▼
                  ┌──────────────┐ ┌──────────────┐
                  │  Candidat    │ │     Job      │
                  │    :8081     │ │    :8082     │
                  ├──────────────┤ ├──────────────┤
                  │ H2 Database  │ │ MySQL DB     │
                  └──────────────┘ └──────────────┘
```

Cette architecture sépare les domaines métier tout en fournissant un point d'accès commun à travers la gateway. Eureka permet aux services de se découvrir dynamiquement au lieu de dépendre uniquement d'adresses codées en dur.
