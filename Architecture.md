# Diagramme d'architecture applicative - Covoit API

```mermaid

graph TB
    subgraph "Client Layer"
        A[Application Mobile]
    end
    
    subgraph "API Layer"
        B[Spring Boot API REST]
        C[Security Filter<br/>JWT Authentication]
        D[Controllers]
    end
    
    subgraph "Business Layer"
        E[Services]
        F[AuthService]
        G[RouteService]
        H[ReservationService]
        I[EmailService]
        J[ProfilService]
    end
    
    subgraph "Data Layer"
        K[Repositories<br/>JPA/Hibernate]
        L[Entities]
    end
    
    subgraph "External Services"
        M[API Brevo<br/>Email Service]
    end
    
    subgraph "Hosting - Render"
        N[(PostgreSQL<br/>Render DB)]
        O[Web Service<br/>Docker Container]
    end
    
    subgraph "CI/CD Pipeline"
        P[GitHub Repository]
        Q[GitHub Actions]
        R[Build & Tests<br/>JaCoCo 81%]
        S[SonarCloud<br/>Quality Analysis]
        T[Deploy Hook<br/>Render]
    end
    
    A -->|HTTP/JSON + JWT| B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    E --> J
    F --> K
    G --> K
    H --> K
    J --> K
    I -->|REST API| M
    K --> L
    L -->|SQL| N
    O -->|Hosts| B
    
    P --> Q
    Q --> R
    R --> S
    S --> T
    T -->|Auto Deploy| O
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style N fill:#e8f5e9
    style M fill:#fce4ec
    style P fill:#f3e5f5
    style O fill:#fff8e1
    style Q fill:#f3e5f5
```



# Diagramme de flux des requêtes - Covoit API


````mermaid

graph LR
    subgraph "Frontend"
        A[Mobile App]
    end
    
    subgraph "Spring Boot Application"
        subgraph "Controllers"
            B1[AuthController]
            B2[RouteController]
            B3[ReservationController]
        end
        
        subgraph "Services"
            C1[AuthService]
            C2[RouteService]
            C3[ReservationService]
            C4[EmailService]
        end
        
        subgraph "Repositories"
            D1[UserRepository]
            D2[RouteRepository]
            D3[ReservationRepository]
            D4[VehicleRepository]
        end
        
        E[JWT Token Filter]
    end
    
    subgraph "External"
        F[(PostgreSQL)]
        G[Brevo API]
    end

    A -->|POST /login| B1
    A -->|POST /register| B1
    B1 --> C1
    C1 --> D1
    
    A -->|GET /routes| B2
    A -->|POST /route| B2
    A -->|DELETE /route/:id| B2
    B2 --> E
    E --> C2
    C2 --> D2
    
    A -->|POST /inscription| B3
    A -->|DELETE /inscription/:id| B3
    B3 --> E
    E --> C3
    C3 --> D3
    C3 --> C4
    
    C4 -->|Send Email| G
    
    D1 --> F
    D2 --> F
    D3 --> F
    D4 --> F
    
    style A fill:#4fc3f7
    style F fill:#81c784
    style G fill:#f06292
    style E fill:#ffd54f


````