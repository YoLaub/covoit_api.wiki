# Soutenance 4 - Covoiturage GRETA

✅ ❌ **POST  GET  PUT PATCH DELETE**

| Verbe HTTP | Route | Query Params (optionnels) | Body (JSON) | User | Admin | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| **POST** | `/register` |  | `{ "email": "...", "password": "..." }` | 🐧 | 🐧 |  |
| **POST** | `/login` |  | `{ "email": "...", "password": "..." }` | 🐧 | 🐧 |  |
|  |  |  |  |  |  |  |
| **POST** | `/cars` |  | `{ "model": "...", "seats": "...", "brand": "...", "carregistration": "..." }` | OUI
(uniquement pour soi) | OUI (uniquement pour soi) | Optionnel : ajouter un champs pour décrire le véhicule |
| **GET**   | `/cars` |  |  | OUI | OUI |  |
| **GET**   | `/cars/{id}` |  |  | OUI | OUI |  |
| **PUT** | `/cars/{id}` |  | `{ "model": "...", "seats": "...", "brand": "...", "carregistration": "..." }` | OUI (uniquement pour son véhicule) | OUI |  |
| **DELETE** | `/cars/{id}` |  |  | OUI (uniquement pour son véhicule) | OUI |  |
|  |  |  |  |  |  |  |
| **GET**  | `/persons` |  |  | NON | OUI |  |
| **GET**  | `/persons/{id}` |  |  | OUI | OUI |  |
| **GET**  | `/persons/{id}/trips-driver` |  |  | OUI | OUI | récupère les trajets où l’utilisateur a été conducteur |
| **GET**  | `/persons/{id}/trips-passenger` |  |  | OUI | OUI | récupère les trajets où l’utilisateur a été passager |
| **POST**   | `/persons` |  | `{"firstname": "...", "lastname": "...", "phone": "..."}` | OUI (uniquement pour soi) | OUI | Pseudo inutile ? |
| **PATCH** | `/persons/{id}` |  | `{"firstname": "...", "lastname": "...", "phone": "...", "status" : "..."}` | OUI (uniquement pour soi) | OUI | passer par le champs “status” pour appliquer un flag “DELETED sur le compte. |
| **DELETE** | `/persons/{id}` |  |  | NON | OUI |  |
|  |  |  |  |  |  |  |
| **GET** | `/brands` |  |  |  |  |  |
| **DELETE** | `/brands/{id}` |  |  |  |  |  |
| **POST**   | `/brands` |  | `{ "name": "..."}` | NON | OUI | **⚠️ FACULTATIF** |
| **PUT** | `/brands/{id}` |  | `{ "name": "..."}` | NON | OUI | **⚠️ FACULTATIF** |
|  |  |  |  |  |  |  |
| **GET** | `/trips` | `startingcity`, `arrivalcity`, `tripdate` |  | OUI | OUI |  |
| **GET** | `/trips/{id}` |  |  | OUI | OUI |  |
| **GET** | `/trips/{id}/person` |  |  | OUI (uniquement les personnes associés à ce trajet) | OUI | récupère les passager du trajet |
| **POST**  | `/trips` |  | `` | OUI (uniquement avec le role conducteur ) | OUI | une personne est “conducteur” dès qu’elle possède une voiture |
| **PATCH** | `/trips/{id}` |  | `` | OUI (conducteur du trajet uniquement) | OUI |  |
| **DELETE** | `/trips/{id}` |  |  |  |  | suppression cascade + envoi d’email pour prévenir les personnes qui étaient positionné dessus |
| **POST**  | `/trips/{id}/person` |  | `{ "person_id": 123 }` |  |  | permet à l’utilisateur de réserver une place sur un trajet |
|  |  |  |  |  |  |  |