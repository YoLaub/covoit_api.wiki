# **Entités principales**

```mermaid

classDiagram
    %% --- MODULE SECURITE & COMPTE ---
    class User {
        +Integer id
        +String email
        +String password
        +String token
        +LocalDateTime lastLoginAt
    }
    class Role {
        +Integer id
        +String label
    }
    class Status {
        +Integer id
        +String label
    }

    %% --- MODULE PROFIL & VEHICULE ---
    class Profil {
        +Integer id
        +String firstname
        +String lastname
        +String phone
    }
    class Vehicle {
        +Integer id
        +Short seats
        +String carregistration
        +String additionalInfo
    }
    class Model {
        +Integer id
        +String label
    }
    class Brand {
        +Integer id
        +String label
    }

    %% --- MODULE TRAJET & LOGISTIQUE ---
    class Route {
        +Integer id
        +Short place
        +LocalDate date
        +LocalTime hour
        +Integer distance
    }
    class Location {
        +Integer id
        +String cityName
        +String postalCode
        +Double latitude
        +Double longitude
    }
    class RouteLocation {
        +String type
    }
    class Icon {
        +Integer id
        +String label
    }
    class Historical {
        +Integer id
        +String comment
        +LocalDateTime createdAt
    }

    %% --- MODULE RESERVATION (Association) ---
    class UserRoute {
        +String roleInRoute
        +String status
        +LocalDateTime createdAt
    }

    %% --- MODULE NOTIFICATION ---
    class Notification {
        +Integer id
        +String contain
    }
    class TypeNotification {
        +Integer id
        +String label
    }
    class UserNotification {
        +Integer id
        +LocalDateTime createdAt
        +Boolean isRead
    }

    %% --- RELATIONS ---
    %% Sécurité
    User "*" -- "1" Role : a un [RESTRICT]
    User "*" -- "1" Status : a un [RESTRICT]
    User "1" -- "1" Profil : définit [CASCADE]

    %% Véhicule
    Profil "1" -- "0..1" Vehicle : possède [CASCADE]
    Vehicle "*" -- "1" Model : appartient à [RESTRICT]
    Model "*" -- "1" Brand : est de marque [CASCADE]

    %% Notifications
    User "1" -- "*" UserNotification : reçoit [CASCADE]
    UserNotification "*" -- "1" Notification : référence [CASCADE]
    Notification "*" -- "0..1" TypeNotification : est de type [SET NULL]

    %% Trajets
    Profil "1" -- "*" Route : conduit [CASCADE]
    Route "*" -- "0..1" Icon : préférences [SET NULL]
    Route "1" -- "*" Historical : logs [CASCADE]
    Route "1" -- "*" RouteLocation : itinéraire [CASCADE]
    RouteLocation "*" -- "1" Location : point géographique [RESTRICT]

    %% Réservations
    Profil "1" -- "*" UserRoute : participe comme passager [CASCADE]
    UserRoute "*" -- "1" Route : est rattaché à [CASCADE]


```

# DTOs Request

```mermaid

classDiagram                                                                                        
    class RegisterRequest {                                                                         
        +String email                                                                               
        +String password                                                                            
    }                                                                                               
                                                                                                    
    class LoginRequest {                                                                            
        +String email                                                                               
        +String password                                                                            
    }                                                                                               
                                                                                                    
    class ProfilRequest {                                                                           
        +String firstname                                                                           
        +String lastname                                                                            
        +String phone                                                                               
    }                                                                                               
                                                                                                    
    class BrandRequest {                                                                            
        +String label                                                                               
    }                                                                                               
                                                                                                    
    class VehicleRequest {                                                                          
        +Short seats                                                                                
        +String carregistration                                                                     
        +String additionalInfo                                                                      
        +Integer modelId                                                                            
    }                                                                                               
                                                                                                    
    class RouteRequest {                                                                            
        +Integer kms                                                                                
        +Short availableSeats                                                                       
        +LocalDate tripDate                                                                         
        +LocalTime tripHour                                                                         
        +Integer iconId                                                                             
        +AddressRequest startingAddress                                                             
        +AddressRequest arrivalAddress                                                              
    }                                                                                               
                                                                                                    
    class AddressRequest {                                                                          
        +String streetNumber                                                                        
        +String streetName                                                                          
        +String postalCode                                                                          
        +String city                                                                                
        +Double latitude                                                                            
        +Double longitude                                                                           
    }                                                                                               
                                                                                                    
    RouteRequest *-- AddressRequest : compose



```

# DTOs Response

```mermaid

 
classDiagram                                                                                        
    class AuthResponse {                                                                            
        +String token                                                                               
        +String email                                                                               
        +String role                                                                                
    }                                                                                               
                                                                                                    
    class BrandResponse {                                                                           
        +Integer id                                                                                 
        +String label                                                                               
    }                                                                                               
                                                                                                    
    class ProfilResponse {                                                                          
        +Integer id                                                                                 
        +String firstname                                                                           
        +String lastname                                                                            
        +String phone                                                                               
        +String email                                                                               
    }                                                                                               
                                                                                                    
    class VehicleResponse {                                                                         
        +Integer id                                                                                 
        +Short seats                                                                                
        +String carregistration                                                                     
        +String additionalInfo                                                                      
        +String modelName                                                                           
        +String brandName                                                                           
    }                                                                                               
                                                                                                    
    class LocationResponse {                                                                        
        +String streetNumber                                                                        
        +String streetName                                                                          
        +String postalCode                                                                          
        +String cityName                                                                            
    }                                                                                               
                                                                                                    
    class RouteResponse {                                                                           
        +Integer id                                                                                 
        +Integer kms                                                                                
        +Short availableSeats                                                                       
        +LocalDate date                                                                             
        +LocalTime hour                                                                             
        +String iconLabel                                                                           
        +String driverName                                                                          
        +LocationResponse departure                                                                 
        +LocationResponse arrival                                                                   
    }                                                                                               
                                                                                                    
    class ReservationResponse {                                                                     
        +Integer routeId                                                                            
        +String status                                                                              
        +LocalDateTime createdAt                                                                    
        +String departureCity                                                                       
        +String arrivalCity                                                                         
        +String tripDate                                                                            
        +String driverName                                                                          
    }                                                                                               
                                                                                                    
    RouteResponse *-- LocationResponse : contains


```
# Services (Interfaces et Implémentations)

```mermaid

classDiagram                                                                                        
    %% Interfaces                                                                                   
    class IAuthService {                                                                            
        <<interface>>                                                                               
        +register(RegisterRequest) AuthResponse                                                     
        +login(String, String) AuthResponse                                                         
    }                                                                                               
                                                                                                    
    class IProfilService {                                                                          
        <<interface>>                                                                               
        +createProfil(ProfilRequest, String) Profil                                                 
        +addVehicle(Vehicle, Integer) Vehicle                                                       
        +updateProfil(Integer, ProfilRequest, String) Profil                                        
        +deleteProfil(Integer, String) void                                                         
        +getDriverTrips(Integer) List~RouteResponse~                                                
        +getPassengerTrips(Integer) List~RouteResponse~                                             
    }                                                                                               
                                                                                                    
    class IRouteService {                                                                           
        <<interface>>                                                                               
        +createRoute(Route, Location, Location, String) Route                                       
        +searchRoutesWithDetails(String, String, LocalDate) List~RouteResponse~                     
        +updateRouteSeats(Integer, Short, String) Route                                             
        +updateRoute(Integer, RouteRequest, String) Route                                           
    }                                                                                               
                                                                                                    
    class IReservationService {                                                                     
        <<interface>>                                                                               
        +reservePlace(Integer, String) ReservationResponse                                          
        +cancelReservation(Integer, String) void                                                    
        +getPassengerReservations(String) List~ReservationResponse~                                 
    }                                                                                               
                                                                                                    
    class IEmailService {                                                                           
        <<interface>>                                                                               
        +sendSimpleMessage(String, String, String) void                                             
    }                                                                                               
                                                                                                    
    %% Implementations                                                                              
    class AuthServiceImpl {                                                                         
        -UserRepository userRepository                                                              
        -JwtTokenProvider tokenProvider                                                             
        -AuthenticationManager authManager                                                          
    }                                                                                               
                                                                                                    
    class ProfilServiceImpl {                                                                       
        -ProfilRepository profilRepository                                                          
        -VehicleRepository vehicleRepository                                                        
        -IRouteService routeService                                                                 
    }                                                                                               
                                                                                                    
    class RouteServiceImpl {                                                                        
        -RouteRepository routeRepository                                                            
        -RouteLocationRepository routeLocationRepository                                            
        -UserRouteRepository userRouteRepository                                                    
    }                                                                                               
                                                                                                    
    class ReservationServiceImpl {                                                                  
        -UserRouteRepository userRouteRepository                                                    
        -IEmailService emailService                                                                 
        -IRouteService routeService                                                                 
    }                                                                                               
                                                                                                    
    class EmailServiceImpl {                                                                        
        -String apiKey (Brevo)                                                                      
        -RestTemplate restTemplate                                                                  
    }                                                                                               
                                                                                                    
    %% Relationships                                                                                
    IAuthService <|.. AuthServiceImpl : implements                                                  
    IProfilService <|.. ProfilServiceImpl : implements                                              
    IRouteService <|.. RouteServiceImpl : implements                                                
    IReservationService <|.. ReservationServiceImpl : implements                                    
    IEmailService <|.. EmailServiceImpl : implements                                                
                                                                                                    
    %% Dependencies between services                                                                
    ProfilServiceImpl --> IRouteService : uses                                                      
    ReservationServiceImpl --> IRouteService : uses                                                 
    ReservationServiceImpl --> IEmailService : uses 
   
````

# Controllers 

```mermaid

classDiagram                                                                                        
    class AuthController {                                                                          
        -IAuthService authService                                                                   
        +register(RegisterRequest) ResponseEntity                                                   
        +login(LoginRequest) ResponseEntity                                                         
    }                                                                                               
                                                                                                    
    class BrandController {                                                                         
        -BrandRepository brandRepository                                                            
        -EntityMapper entityMapper                                                                  
        +getAll() ResponseEntity                                                                    
        +create(BrandRequest) ResponseEntity                                                        
        +update(Integer, BrandRequest) ResponseEntity                                               
        +delete(Integer) ResponseEntity                                                             
    }                                                                                               
                                                                                                    
    class ProfilController {                                                                        
        -IProfilService profilService                                                               
        -EntityMapper entityMapper                                                                  
        +create(ProfilRequest, Principal) ResponseEntity                                            
        +update(Integer, ProfilRequest, Principal) ResponseEntity                                   
        +delete(Integer, Principal) ResponseEntity                                                  
        +getTripsAsDriver(Integer) ResponseEntity                                                   
        +getTripsAsPassenger(Integer) ResponseEntity                                                
        +getAll() ResponseEntity                                                                    
        +getById(Integer) ResponseEntity                                                            
    }                                                                                               
                                                                                                    
    class ReservationController {                                                                   
        -IReservationService reservationService                                                     
        +reserve(Integer, Principal) ResponseEntity                                                 
        +getMyReservations(Principal) ResponseEntity                                                
        +cancel(Integer, Principal) ResponseEntity                                                  
        +getRoutePassengers(Integer) ResponseEntity                                                 
    }                                                                                               
                                                                                                    
    class RouteController {                                                                         
        -IRouteService routeService                                                                 
        -EntityMapper entityMapper                                                                  
        -IconRepository iconRepository                                                              
        +search(String, String, LocalDate) ResponseEntity                                           
        +create(RouteRequest, Principal) ResponseEntity                                             
        +update(Integer, RouteRequest, Principal) ResponseEntity                                    
        +updateSeats(Integer, Map, Principal) ResponseEntity                                        
        +getById(Integer) ResponseEntity                                                            
        +delete(Integer, Principal) ResponseEntity                                                  
    }                                                                                               
                                                                                                    
    class VehicleController {                                                                       
        -IProfilService profilService                                                               
        -ProfilRepository profilRepository                                                          
        -ModelRepository modelRepository                                                            
        -EntityMapper entityMapper                                                                  
        +create(VehicleRequest, Principal) ResponseEntity                                           
        +getMyVehicle(Principal) ResponseEntity                                                     
        +update(Integer, VehicleRequest, Principal) ResponseEntity                                  
        +delete(Integer, Principal) ResponseEntity                                                  
        +getAllCars() ResponseEntity                                                                
        +getCarById(Integer) ResponseEntity                                                         
    }                                                                                               
                                                                                                    
    %% Relations avec les interfaces de services                                                    
    AuthController --> IAuthService : uses                                                          
    ProfilController --> IProfilService : uses                                                      
    ReservationController --> IReservationService : uses                                            
    RouteController --> IRouteService : uses                                                        
    VehicleController --> IProfilService : uses                                                     
                                                                                                    
    %% Relations avec les mappers et repos                                                          
    BrandController --> EntityMapper : uses                                                         
    ProfilController --> EntityMapper : uses                                                        
    RouteController --> EntityMapper : uses                                                         
    VehicleController --> EntityMapper : uses
    VehicleController --> ModelRepository : uses
    VehicleController --> ProfilRepository : uses
    RouteController --> IconRepository : uses
    BrandController --> BrandRepository : uses


````


# Security

````mermaid

classDiagram                                                                                        
    class SecurityConfig {                                                                          
        <<Configuration>>                                                                           
        +passwordEncoder() PasswordEncoder                                                          
        +filterChain(HttpSecurity, JwtAuthenticationFilter) SecurityFilterChain                     
        +authenticationManager(AuthenticationConfiguration) AuthenticationManager                   
    }                                                                                               
                                                                                                    
    class JwtAuthenticationFilter {                                                                 
        <<Filter>>                                                                                  
        -JwtTokenProvider tokenProvider                                                             
        -CustomUserDetailsService userDetailsService                                                
        #doFilterInternal(HttpServletRequest, HttpServletResponse, FilterChain) void                
    }                                                                                               
                                                                                                    
    class JwtTokenProvider {                                                                        
        <<Utility>>                                                                                 
        -String JWT_SECRET                                                                          
        -long JWT_EXPIRATION                                                                        
        +generateToken(String) String                                                               
        +getEmailFromToken(String) String                                                           
        +validateToken(String) boolean                                                              
    }                                                                                               
                                                                                                    
    class CustomUserDetailsService {                                                                
        <<Service>>                                                                                 
        -UserRepository userRepository                                                              
        +loadUserByUsername(String) UserDetails                                                     
    }                                                                                               
                                                                                                    
    class UserDetailsService {                                                                      
        <<Interface>>                                                                               
        +loadUserByUsername(String) UserDetails                                                     
    }                                                                                               
                                                                                                    
    class PasswordEncoder {                                                                         
        <<Interface>>                                                                               
        +encode(CharSequence) String                                                                
        +matches(CharSequence, String) boolean                                                      
    }                                                                                               
                                                                                                    
    class AuthServiceImpl {                                                                         
        <<Service>>                                                                                 
        -AuthenticationManager authenticationManager                                                
        -PasswordEncoder passwordEncoder                                                            
        -JwtTokenProvider tokenProvider                                                             
        +login(String, String) AuthResponse                                                         
        +register(RegisterRequest) AuthResponse                                                     
    }                                                                                               
                                                                                                    
    %% Relations                                                                                    
    SecurityConfig ..> JwtAuthenticationFilter : registers                                          
    SecurityConfig ..> PasswordEncoder : defines                                                    
    JwtAuthenticationFilter --> JwtTokenProvider : uses                                             
    JwtAuthenticationFilter --> CustomUserDetailsService : uses                                     
    CustomUserDetailsService --|> UserDetailsService : implements                                   
    AuthServiceImpl --> PasswordEncoder : uses                                                      
    AuthServiceImpl --> JwtTokenProvider : uses
    AuthServiceImpl --> AuthenticationManager : uses
    CustomUserDetailsService --> UserRepository : uses

````

