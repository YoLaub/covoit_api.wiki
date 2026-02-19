# **Entités principales**

```mermaid

classDiagram
    class UserAccount {
        -Long id
        -String email
        -String password
        -String token
        -String resetPasswordToken
        -LocalDateTime resetPasswordExpiresAt
        -String status
        -Role role
        -UserProfil profil
        -Set~UserNotification~ userNotifications
        +isActive()
        +hasCompletedProfile()
    }

    class UserProfil {
        -Long id
        -String firstname
        -String lastname
        -String phone
        -UserAccount account
        -Set~Vehicle~ vehicles
        -Set~UserRoute~ userRoutes
        +getFullName()
        +isDriver()
        +getAvailableRoutes()
        +getReservations()
    }

    class Role {
        -Long id
        -String label
        -Set~UserAccount~ users
        +hasPermission(String)
    }

    class Route {
        -Long id
        -Integer kms
        -Short availableSeats
        -LocalDateTime tripDatetime
        -UserProfil driver
        -Icon icon
        -Set~UserRoute~ userRoutes
        -Set~RouteLocation~ routeLocations
        -Set~Historical~ historicals
        +getAvailableSeats()
        +getDriver()
        +getPassengers()
        +isFullyBooked()
        +getStartingLocation()
        +getArrivalLocation()
    }

    class Location {
        -Long id
        -String streetNumber
        -String streetName
        -String postalCode
        -String cityName
        -BigDecimal latitude
        -BigDecimal longitude
        -Set~RouteLocation~ routeLocations
        +getCoordinates()
        +getFullAddress()
    }

    class Vehicle {
        -Long id
        -Short seats
        -String carregistration
        -String additionalInfo
        -Model model
        -UserProfil owner
        +getFullDescription()
        +getBrandName()
    }

    class Brand {
        -Long id
        -String label
        -Set~Model~ models
    }

    class Model {
        -Long id
        -String label
        -Brand brand
        -Set~Vehicle~ vehicles
        +getFullName()
    }

    class Icon {
        -Long id
        -String label
        -Set~Route~ routes
    }

    class Notification {
        -Long id
        -String contain
        -TypeNotification typeNotification
        -Set~UserNotification~ userNotifications
    }

    class TypeNotification {
        -Long id
        -String label
        -Set~Notification~ notifications
    }

    class Historical {
        -Long id
        -String comment
        -LocalDateTime createdAt
        -Route route
    }

    class UserRoute {
        -UserProfil userProfil
        -Route route
        -String roleInRoute
        -String status
        -LocalDateTime createdAt
        +isPassenger()
        +isConfirmed()
        +isPending()
    }

    class RouteLocation {
        -Route route
        -Location location
        -String type
        +isStarting()
        +isArrival()
    }

    class UserNotification {
        -UserAccount userAccount
        -Notification notification
        -LocalDateTime createdAt
        -Boolean isRead
        +markAsRead()
    }

    UserAccount "1" --> "1" Role : has
    UserAccount "1" --> "0..1" UserProfil : has
    UserAccount "1" --> "*" UserNotification : receives
    
    UserProfil "1" --> "1" UserAccount : belongs to
    UserProfil "1" --> "*" Vehicle : owns
    UserProfil "1" --> "*" UserRoute : participates
    UserProfil "1" --> "*" Route : creates as driver
    
    Route "1" --> "1" UserProfil : driven by
    Route "1" --> "0..1" Icon : has
    Route "1" --> "*" UserRoute : contains
    Route "1" --> "*" RouteLocation : has
    Route "1" --> "*" Historical : tracks
    
    Vehicle "*" --> "1" Model : has
    Vehicle "*" --> "1" UserProfil : belongs to
    Model "*" --> "1" Brand : belongs to
    
    Location "1" --> "*" RouteLocation : referenced in
    
    Notification "*" --> "0..1" TypeNotification : has type
    Notification "1" --> "*" UserNotification : sent to
    
    UserRoute "*" --> "1" UserProfil : links
    UserRoute "*" --> "1" Route : links
    
    RouteLocation "*" --> "1" Route : belongs to
    RouteLocation "*" --> "1" Location : references
    
    UserNotification "*" --> "1" UserAccount : belongs to
    UserNotification "*" --> "1" Notification : references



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

