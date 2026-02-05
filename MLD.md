# **Schéma**



````mermaid
erDiagram
    icon ||--o{ route : "defines"
    icon {
        SERIAL Id_icon PK
        VARCHAR label UK
    }

    brand ||--o{ model : "contains"
    brand {
        SERIAL Id_brand PK
        VARCHAR label UK
    }

    model ||--o{ vehicule : "used_by"
    model {
        SERIAL Id_model PK
        VARCHAR label
        INT Id_brand FK
    }

    role_user ||--o{ user_profil : "assigns"
    role_user {
        SERIAL Id_role PK
        VARCHAR label UK
    }

    location ||--o{ route_location : "located_in"
    location {
        SERIAL Id_location PK
        VARCHAR label_address
        VARCHAR city
        VARCHAR postcode
        DECIMAL latitude
        DECIMAL longitude
    }

    type_notif ||--o{ notification : "categorizes"
    type_notif {
        SERIAL Id_type_notif PK
        VARCHAR label UK
    }

    user_profil ||--o{ vehicule : "owns"
    user_profil ||--o{ user_route : "participates"
    user_profil ||--o{ user_notification : "receives"
    user_profil {
        SERIAL Id_User PK
        VARCHAR pseudo UK
        VARCHAR email UK
        VARCHAR password
        VARCHAR token UK
        VARCHAR reset_password_token UK
        DATE reset_password_expires_at
        TIMESTAMP last_login_at
        BOOLEAN etat
        INT Id_role FK
    }

    route ||--o{ historical : "tracked_by"
    route ||--o{ user_route : "involves"
    route ||--o{ route_location : "passes_through"
    route {
        SERIAL Id_route PK
        SMALLINT place
        DATE date_
        TIME hour_
        INT distance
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

    notification ||--o{ user_notification : "sent_to"
    notification {
        SERIAL Id_notification PK
        TEXT contain UK
        INT Id_type_notif FK
    }

    user_route {
        INT Id_User FK "PK"
        INT Id_route FK "PK"
        VARCHAR role_in_route
        VARCHAR status
    }

    user_notification {
        INT Id_User FK "PK"
        INT Id_notification FK "PK"
        TIMESTAMP created_at
        BOOLEAN is_read
    }

    route_location {
        INT Id_route FK "PK"
        INT Id_location FK "PK"
        VARCHAR type
    }

````



