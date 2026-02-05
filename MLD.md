# **Schéma**



````mermaid
erDiagram
    ICON {
        int Id_icon PK
        varchar label
    }
    BRAND {
        int Id_brand PK
        varchar label
    }
    MODEL {
        int Id_model PK
        varchar label
        int Id_brand FK
    }
    NOTIFICATION {
        int Id_notification PK
        text contain
        varchar type
    }
    ROLE_USER {
        int Id_role PK
        varchar label
    }
    LOCATION {
        int Id_location PK
        varchar label_address
        varchar city
        varchar postcode
        decimal latitude
        decimal longitude
    }
    USER_PROFIL {
        int Id_User PK
        varchar pseudo
        varchar email
        varchar password
        varchar token
        int Id_role FK
    }
    ROUTE {
        int Id_route PK
        byte place
        date date_
        time hour_
        int distance
        int Id_icon FK
    }
    VEHICULE {
        int Id_vehicule PK
        byte place
        int Id_model FK
        int Id_User FK
    }
    HISTORICAL {
        int Id_historical PK
        text comment
        datetime created_at
        int Id_route FK
    }
    USER_ROUTE {
        int Id_User PK, FK
        int Id_route PK, FK
        varchar role_in_route
        varchar status
    }
    USER_NOTIFICATION {
        int Id_User PK, FK
        int Id_notification PK, FK
        datetime created_at
        logical is_read
    }
    ROUTE_LOCATION {
        int Id_route PK, FK
        int Id_location PK, FK
        varchar type PK
    }

    BRAND ||--o{ MODEL : "possède"
    MODEL ||--o{ VEHICULE : "identifie"
    USER_PROFIL ||--o{ VEHICULE : "détient"
    ROLE_USER ||--o{ USER_PROFIL : "définit"
    ICON ||--o{ ROUTE : "illustre"
    ROUTE ||--o{ HISTORICAL : "consigne"
    USER_PROFIL ||--o{ USER_ROUTE : "est_lié"
    ROUTE ||--o{ USER_ROUTE : "concerne"
    USER_PROFIL ||--o{ USER_NOTIFICATION : "reçoit"
    NOTIFICATION ||--o{ USER_NOTIFICATION : "est_envoyée"
    ROUTE ||--o{ ROUTE_LOCATION : "passe_par"
    LOCATION ||--o{ ROUTE_LOCATION : "est_située"

````



