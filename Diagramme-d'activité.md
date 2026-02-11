# 1. Diagramme d'activité - Inscription et Création de Profil

```mermaid

flowchart TD
    Start([Utilisateur souhaite s'inscrire]) --> Register[POST /register<br/>email + password]
    Register --> RegisterSuccess{Inscription<br/>réussie ?}
    
    RegisterSuccess -->|Non| RegisterError[Afficher erreur<br/>email déjà utilisé]
    RegisterError --> End1([Fin])
    
    RegisterSuccess -->|Oui| Login[POST /login<br/>email + password]
    Login --> ReceiveToken[Recevoir token JWT]
    ReceiveToken --> CreateProfil[POST /persons<br/>firstname, lastname, phone]
    
    CreateProfil --> ProfilSuccess{Profil créé ?}
    ProfilSuccess -->|Non| ProfilError[Afficher erreur]
    ProfilError --> End2([Fin])
    
    ProfilSuccess -->|Oui| ProfilComplete[Profil complet]
    ProfilComplete --> End3([Accès complet à l'application])

```

# 2. Diagramme d'activité - Recherche et Réservation de Trajet

```mermaid

flowchart TD
    Start([Utilisateur authentifié]) --> Search[GET /trips<br/>avec filtres ville et date]
    Search --> HasResults{Trajets<br/>trouvés ?}
    
    HasResults -->|Non| NoResults[Afficher message<br/>Aucun trajet disponible]
    NoResults --> End1([Fin])
    
    HasResults -->|Oui| DisplayList[Afficher liste des trajets]
    DisplayList --> SelectTrip[Sélectionner un trajet]
    SelectTrip --> GetDetail[GET /trips/id]
    
    GetDetail --> CheckSeats{Places<br/>disponibles ?}
    CheckSeats -->|Non| FullTrip[Afficher Complet]
    FullTrip --> End2([Fin])
    
    CheckSeats -->|Oui| Reserve[POST /trips/id/person]
    Reserve --> ReserveSuccess{Réservation<br/>réussie ?}
    
    ReserveSuccess -->|Non| ReserveError[Afficher erreur]
    ReserveError --> End3([Fin])
    
    ReserveSuccess -->|Oui| SendEmail[Envoi email au conducteur<br/>via API Brevo]
    SendEmail --> Confirmation[Afficher confirmation]
    Confirmation --> End4([Fin - Réservation confirmée])

```

# 3-Diagramme d'activité - Publication de Trajet.

```mermaid

flowchart TD
    Start([Conducteur souhaite publier]) --> CheckProfil{A un profil<br/>complet ?}
    
    CheckProfil -->|Non| ErrorNoProfil[Erreur: Créer un profil d'abord]
    ErrorNoProfil --> End1([Fin])
    
    CheckProfil -->|Oui| CheckVehicle{Possède un<br/>véhicule ?}
    
    CheckVehicle -->|Non| CreateVehicle[POST /cars<br/>model, seats, brand]
    CreateVehicle --> VehicleCreated[Véhicule créé]
    
    CheckVehicle -->|Oui| VehicleCreated
    VehicleCreated --> FillForm[Remplir formulaire trajet<br/>kms, datetime, seats, addresses]
    
    FillForm --> PostTrip[POST /trips]
    PostTrip --> ValidateData{Données<br/>valides ?}
    
    ValidateData -->|Non| ValidationError[Afficher erreurs de validation]
    ValidationError --> FillForm
    
    ValidateData -->|Oui| CreateRoute[Créer route + locations]
    CreateRoute --> TripCreated[Trajet publié]
    TripCreated --> ShowMyTrips[GET /persons/id/trips-driver<br/>Afficher mes trajets]
    ShowMyTrips --> End2([Fin - Trajet disponible])


```

# 4. Diagramme d'activité - Gestion de Réservation (Conducteur)

```mermaid

flowchart TD
    Start([Conducteur consulte son trajet]) --> GetTrip[GET /trips/id]
    GetTrip --> GetPassengers[GET /trips/id/person]
    GetPassengers --> ShowPassengers[Afficher liste des passagers]
    
    ShowPassengers --> Action{Action<br/>choisie}
    
    Action -->|Envoyer email| SendEmailPassengers[Envoi email à tous<br/>via API Brevo]
    SendEmailPassengers --> EmailSent[Email envoyé]
    EmailSent --> End1([Fin])
    
    Action -->|Modifier trajet| UpdateTrip[PATCH /trips/id]
    UpdateTrip --> UpdateSuccess{Modification<br/>réussie ?}
    UpdateSuccess -->|Non| UpdateError[Afficher erreur]
    UpdateError --> End2([Fin])
    UpdateSuccess -->|Oui| NotifyPassengers[Notifier les passagers]
    NotifyPassengers --> End3([Fin])
    
    Action -->|Annuler trajet| ConfirmDelete{Confirmer<br/>suppression ?}
    ConfirmDelete -->|Non| End4([Fin])
    ConfirmDelete -->|Oui| DeleteTrip[DELETE /trips/id]
    DeleteTrip --> CascadeDelete[Suppression cascade]
    CascadeDelete --> EmailCancellation[Email automatique]
    EmailCancellation --> End5([Fin - Trajet annulé])

```

# 5. Diagramme d'activité - Annulation de Réservation (Passager)

```mermaid

flowchart TD
    Start([Passager consulte ses réservations]) --> GetReservations[GET /persons/id/trips-passenger]
    GetReservations --> ShowReservations[Afficher mes réservations]
    
    ShowReservations --> SelectReservation[Sélectionner une réservation]
    SelectReservation --> GetDetail[GET /trips/id]
    GetDetail --> ShowDetail[Afficher détails du trajet]
    
    ShowDetail --> CancelAction{Annuler la<br/>réservation ?}
    
    CancelAction -->|Non| End1([Fin])
    
    CancelAction -->|Oui| ConfirmCancel{Confirmer<br/>annulation ?}
    ConfirmCancel -->|Non| End2([Fin])
    
    ConfirmCancel -->|Oui| DeleteReservation[DELETE user_route]
    DeleteReservation --> UpdateSeats[Incrémenter places disponibles]
    UpdateSeats --> NotifyDriver[Email au conducteur<br/>via API Brevo]
    NotifyDriver --> ShowConfirmation[Afficher confirmation]
    ShowConfirmation --> End3([Fin - Réservation annulée])


```

#  6. Diagramme d'activité - Gestion du Compte Utilisateur

```mermaid

flowchart TD
    Start([Utilisateur accède à son compte]) --> GetProfil[GET /persons/id]
    GetProfil --> ShowInfo[Afficher informations<br/>nom, prénom, phone]
    
    ShowInfo --> Action{Action<br/>choisie}
    
    Action -->|Modifier profil| UpdateForm[Modifier firstname,<br/>lastname, phone]
    UpdateForm --> PatchProfil[PATCH /persons/id]
    PatchProfil --> UpdateSuccess{Modification<br/>réussie ?}
    UpdateSuccess -->|Non| UpdateError[Afficher erreur]
    UpdateError --> End1([Fin])
    UpdateSuccess -->|Oui| ShowConfirm1[Afficher confirmation]
    ShowConfirm1 --> End2([Fin])
    
    Action -->|Gérer véhicule| HasVehicle{Possède un<br/>véhicule ?}
    HasVehicle -->|Non| CreateVehicle[POST /cars]
    CreateVehicle --> End3([Fin])
    HasVehicle -->|Oui| VehicleAction{Action véhicule}
    VehicleAction -->|Modifier| UpdateVehicle[PUT /cars/id]
    UpdateVehicle --> End4([Fin])
    VehicleAction -->|Supprimer| DeleteVehicle[DELETE /cars/id]
    DeleteVehicle --> End5([Fin])
    
    Action -->|Désactiver compte| ConfirmDisable{Confirmer<br/>désactivation ?}
    ConfirmDisable -->|Non| End6([Fin])
    ConfirmDisable -->|Oui| PatchStatus[PATCH /persons/id<br/>status = DELETED]
    PatchStatus --> Logout[Déconnexion]
    Logout --> End7([Fin - Compte désactivé])
    
    Action -->|Déconnexion| End8([Fin])


```
