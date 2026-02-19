# **Schéma**



````mermaid

erDiagram
    role_user {
        SERIAL Id_role PK
        VARCHAR label UK
    }

    status {
        SERIAL Id_status PK
        VARCHAR label UK
    }

    icon {
        SERIAL Id_icon PK
        VARCHAR label UK
    }

    brand {
        SERIAL Id_brand PK
        VARCHAR label UK
    }

    type_notif {
        SERIAL Id_type_notif PK
        VARCHAR label UK
    }

    model {
        SERIAL Id_model PK
        VARCHAR label
        INT Id_brand FK
    }

    user_account {
        SERIAL Id_account PK
        VARCHAR email UK
        VARCHAR password
        VARCHAR token UK
        VARCHAR reset_password_token UK
        TIMESTAMP reset_password_expires_at
        INT Id_status FK
        INT Id_role FK
    }

    user_profil {
        SERIAL Id_profil PK
        VARCHAR firstname
        VARCHAR lastname
        VARCHAR phone
        INT Id_account FK "UK"
    }

    vehicule {
        SERIAL Id_vehicule PK
        SMALLINT seats
        VARCHAR carregistration UK
        TEXT additional_info
        INT Id_model FK
        INT Id_profil FK
    }

    route {
        SERIAL Id_route PK
        INT kms
        SMALLINT available_seats
        TIMESTAMP trip_datetime
        INT Id_profil FK
        INT Id_icon FK
    }

    location {
        SERIAL Id_location PK
        VARCHAR street_number
        VARCHAR street_name
        VARCHAR postal_code
        VARCHAR city_name
        DECIMAL latitude
        DECIMAL longitude
    }

    route_location {
        INT Id_route PK "FK"
        INT Id_location PK "FK"
        VARCHAR type
    }

    historical {
        SERIAL Id_historical PK
        TEXT comment
        TIMESTAMP created_at
        INT Id_route FK
    }

    user_route {
        INT Id_profil PK "FK"
        INT Id_route PK "FK"
        VARCHAR role_in_route
        VARCHAR status
        TIMESTAMP created_at
    }

    notification {
        SERIAL Id_notification PK
        TEXT contain UK
        INT Id_type_notif FK
    }

    user_notification {
        SERIAL Id_user_notification PK
        INT Id_account FK
        INT Id_notification FK
        TIMESTAMP created_at
        BOOLEAN is_read
    }

    %% Relations avec cascades
    role_user ||--o{ user_account : "RESTRICT"
    status ||--o{ user_account : "RESTRICT"
    user_account ||--|| user_profil : "CASCADE"
    user_profil ||--o| vehicule : "CASCADE"
    model ||--o{ vehicule : "RESTRICT"
    brand ||--o{ model : "CASCADE"
    user_profil ||--o{ route : "CASCADE"
    icon ||--o{ route : "SET NULL"
    route ||--o{ historical : "CASCADE"
    route ||--o{ route_location : "CASCADE"
    location ||--o{ route_location : "RESTRICT"
    user_profil ||--o{ user_route : "CASCADE"
    route ||--o{ user_route : "CASCADE"
    type_notif ||--o{ notification : "SET NULL"
    notification ||--o{ user_notification : "CASCADE"
    user_account ||--o{ user_notification : "CASCADE"

````



