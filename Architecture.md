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
            B4[UserController]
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