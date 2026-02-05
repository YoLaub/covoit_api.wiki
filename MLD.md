# **Schéma**



````mermaid
erDiagram
    icon {
        SERIAL Id_icon PK
        VARCHAR label UK
    }

    brand {
        SERIAL Id_brand PK
        VARCHAR label UK
    }

    model {
        SERIAL Id_model PK
        VARCHAR label
        INT Id_brand FK
    }

    notification {
        SERIAL Id_notification PK
        TEXT contain UK
        VARCHAR type
    }

    role_user {
        SERIAL Id_role PK
        VARCHAR label UK
    }

    user_profil {
        SERIAL Id_User PK
        VARCHAR pseudo UK
        VARCHAR email UK
        VARCHAR password
        VARCHAR token UK
        VARCHAR reset_password_token UK
        DATE reset_password_expires_at
        TIMESTAMP last_login_at
        INT Id_role FK
    }

    route {
        SERIAL Id_route PK
        SMALLINT place
        DATE date_
        TIME hour_
        INT distance
        DECIMAL start_longitude
        DECIMAL start_latitude
        DECIMAL end_longitude
        DECIMAL end_latitude
        INT Id_icon FK
    }

    vehicule {
        SERIAL Id_vehicule PK
        SMALLINT place
        TEXT additional_info
        INT Id_model FK
        INT Id_User FK
    }

    historical {
        SERIAL Id_historical PK
        TEXT comment
        TIMESTAMP created_at
        INT Id_route FK
    }

    user_route {
        INT Id_User PK, FK
        INT Id_route PK, FK
        VARCHAR role_in_route
        VARCHAR status
    }

    user_notification {
        INT Id_User PK, FK
        INT Id_notification PK, FK
        TIMESTAMP created_at
        BOOLEAN is_read
    }

    brand ||--o{ model : "contient"
    model ||--o{ vehicule : "identifie"
    user_profil ||--o{ vehicule : "possède"
    role_user ||--o{ user_profil : "définit"
    icon ||--o{ route : "illustre"
    route ||--o{ historical : "possède"
    user_profil ||--o{ user_route : "participe"
    route ||--o{ user_route : "inclut"
    user_profil ||--o{ user_notification : "reçoit"
    notification ||--o{ user_notification : "est_envoyée"

````



