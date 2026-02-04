```mermaid

graph TB
    subgraph "Client Layer"
        A[Application Mobile]
    end
    
    subgraph "API Layer"
        B[Spring Boot API REST]
        C[Security Filter<br/>Token Authentication]
        D[Controllers]
    end
    
    subgraph "Business Layer"
        E[Services]
        F[UserService]
        G[RouteService]
        H[ReservationService]
        I[EmailService]
    end
    
    subgraph "Data Layer"
        J[Repositories<br/>JPA/Hibernate]
        K[Entities]
    end
    
    subgraph "External Services"
        L[API Brevo<br/>Email Service]
    end
    
    subgraph "Database"
        M[(PostgreSQL)]
    end
    
    subgraph "CI/CD Pipeline"
        N[GitHub/GitLab]
        O[Tests Integration<br/>SpringBootTest]
        P[SonarQube<br/>Quality Analysis]
        Q[Deploy WAR]
    end

    A -->|HTTP/JSON + Token| B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    F --> J
    G --> J
    H --> J
    I -->|REST API| L
    J --> K
    K -->|SQL| M
    
    N --> O
    O --> P
    P --> Q
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style M fill:#e8f5e9
    style L fill:#fce4ec
    style N fill:#f3e5f5
```