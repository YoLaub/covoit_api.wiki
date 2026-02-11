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

# **DTOs Request**

```mermaid

classDiagram
    class LoginRequest {
        -String email
        -String password
        +validate()
    }

    class RegisterRequest {
        -String email
        -String password
        -String confirmPassword
        +validate()
        +passwordsMatch()
    }

    class CreateProfilRequest {
        -String firstname
        -String lastname
        -String phone
        +validate()
    }

    class UpdateProfilRequest {
        -String firstname
        -String lastname
        -String phone
        +validate()
    }

    class CreateRouteRequest {
        -Integer kms
        -LocalDateTime tripDatetime
        -Short availableSeats
        -AddressRequest startingAddress
        -AddressRequest arrivalAddress
        +validate()
    }

    class AddressRequest {
        -String streetNumber
        -String streetName
        -String postalCode
        -String cityName
        +validate()
    }

    class SearchRouteRequest {
        -String startingCity
        -String arrivalCity
        -LocalDate tripDate
        +validate()
    }

    class ReservationRequest {
        +validate()
    }

    class CreateVehicleRequest {
        -String model
        -Short seats
        -String brand
        -String carregistration
        +validate()
    }

    class UpdateAccountStatusRequest {
        -String status
        +validate()
    }

    CreateRouteRequest --> AddressRequest : uses



```

# ** DTOs Response**

```mermaid

 
classDiagram
    class AuthResponse {
        -String token
        -Long accountId
        -String email
        -String role
        -Boolean hasCompletedProfile
    }

    class UserProfilResponse {
        -Long profilId
        -Long accountId
        -String firstname
        -String lastname
        -String phone
        -String status
        -Boolean hasVehicle
        -VehicleResponse vehicle
    }

    class DriverResponse {
        -Long profilId
        -String firstname
        -String lastname
        -String phone
        -String email
    }

    class PassengerResponse {
        -Long profilId
        -String firstname
        -String lastname
        -String phone
        -String email
    }

    class RouteResponse {
        -Long id
        -LocationResponse startingAddress
        -LocationResponse arrivalAddress
        -LocalDateTime tripDatetime
        -Integer kms
        -Short availableSeats
        -String driverName
        -String iconLabel
    }

    class RouteDetailResponse {
        -Long id
        -LocationResponse startingAddress
        -LocationResponse arrivalAddress
        -LocalDateTime tripDatetime
        -Integer kms
        -Short availableSeats
        -DriverResponse driver
        -List~PassengerResponse~ passengers
        -VehicleResponse vehicle
    }

    class ReservationResponse {
        -Long id
        -RouteResponse route
        -String status
        -String roleInRoute
        -LocalDateTime createdAt
    }

    class ApiResponse~T~ {
        -Boolean success
        -String message
        -T data
        -LocalDateTime timestamp
    }

    class VehicleResponse {
        -Long id
        -String brand
        -String model
        -Short seats
        -String carregistration
    }

    class LocationResponse {
        -Long id
        -String streetNumber
        -String streetName
        -String postalCode
        -String cityName
        -BigDecimal latitude
        -BigDecimal longitude
    }

    RouteDetailResponse --> DriverResponse : contains
    RouteDetailResponse --> PassengerResponse : contains
    RouteDetailResponse --> VehicleResponse : contains
    RouteDetailResponse --> LocationResponse : contains
    RouteResponse --> LocationResponse : contains
    UserProfilResponse --> VehicleResponse : contains
    ReservationResponse --> RouteResponse : contains


```
# **Services (Interfaces et Implémentations)**

```mermaid

classDiagram
    class IAuthService {
        <<interface>>
        +login(LoginRequest) AuthResponse
        +register(RegisterRequest) AuthResponse
        +validateToken(String) boolean
    }

    class IUserService {
        <<interface>>
        +getUserById(Long) UserResponse
        +updateUser(Long, UpdateUserRequest) UserResponse
        +deleteUser(Long) void
        +getAllUsers() List~UserResponse~
    }

    class IRouteService {
        <<interface>>
        +createRoute(CreateRouteRequest) RouteResponse
        +getRouteById(Long) RouteDetailResponse
        +searchRoutes(SearchRouteRequest) List~RouteResponse~
        +deleteRoute(Long) void
        +getAllRoutes() List~RouteResponse~
        +getRoutesByDriver(Long) List~RouteResponse~
    }

    class IReservationService {
        <<interface>>
        +createReservation(ReservationRequest) ReservationResponse
        +cancelReservation(Long) void
        +getReservationsByUser(Long) List~ReservationResponse~
        +getPassengersByRoute(Long) List~PassengerResponse~
    }

    class IVehicleService {
        <<interface>>
        +createVehicle(CreateVehicleRequest) VehicleResponse
        +updateVehicle(Long, CreateVehicleRequest) VehicleResponse
        +deleteVehicle(Long) void
        +getVehiclesByUser(Long) List~VehicleResponse~
    }

    class IEmailService {
        <<interface>>
        +sendReservationConfirmation(User, Route) void
        +sendCancellationNotification(User, Route) void
        +sendEmailToDriver(User, Route, String) void
        +sendEmailToPassengers(Route, String) void
    }

    class INotificationService {
        <<interface>>
        +createNotification(User, String, TypeNotification) void
        +getUnreadNotifications(Long) List~Notification~
        +markAsRead(Long, Long) void
    }

    class AuthServiceImpl {
        -UserRepository userRepository
        -JwtTokenProvider tokenProvider
        -PasswordEncoder passwordEncoder
        +login(LoginRequest) AuthResponse
        +register(RegisterRequest) AuthResponse
        +validateToken(String) boolean
    }

    class RouteServiceImpl {
        -RouteRepository routeRepository
        -RouteMapper routeMapper
        -IReservationService reservationService
        -INotificationService notificationService
        +createRoute(CreateRouteRequest) RouteResponse
        +searchRoutes(SearchRouteRequest) List~RouteResponse~
    }

    class ReservationServiceImpl {
        -UserRouteRepository userRouteRepository
        -RouteRepository routeRepository
        -IEmailService emailService
        -INotificationService notificationService
        +createReservation(ReservationRequest) ReservationResponse
        +cancelReservation(Long) void
    }

    class EmailServiceImpl {
        -RestTemplate restTemplate
        -String brevoApiKey
        -String brevoApiUrl
        +sendReservationConfirmation(User, Route) void
        +sendEmailToDriver(User, Route, String) void
    }

    IAuthService <|.. AuthServiceImpl : implements
    IUserService <|.. UserServiceImpl : implements
    IRouteService <|.. RouteServiceImpl : implements
    IReservationService <|.. ReservationServiceImpl : implements
    IVehicleService <|.. VehicleServiceImpl : implements
    IEmailService <|.. EmailServiceImpl : implements
    INotificationService <|.. NotificationServiceImpl : implements
````

# **Controllers **

```mermaid

classDiagram
    class AuthController {
        -IAuthService authService
        +login(LoginRequest) ResponseEntity~AuthResponse~
        +register(RegisterRequest) ResponseEntity~AuthResponse~
        +refreshToken() ResponseEntity~AuthResponse~
    }

    class ProfilController {
        -IProfilService profilService
        +createProfil(CreateProfilRequest) ResponseEntity~UserProfilResponse~
        +getProfil(Long) ResponseEntity~UserProfilResponse~
        +updateProfil(Long, UpdateProfilRequest) ResponseEntity~UserProfilResponse~
        +updateStatus(Long, UpdateAccountStatusRequest) ResponseEntity~Void~
        +getProfilTripsDriver(Long) ResponseEntity~List~RouteResponse~~
        +getProfilTripsPassenger(Long) ResponseEntity~List~RouteResponse~~
    }

    class RouteController {
        -IRouteService routeService
        +createRoute(CreateRouteRequest) ResponseEntity~RouteResponse~
        +getRoute(Long) ResponseEntity~RouteDetailResponse~
        +searchRoutes(SearchRouteRequest) ResponseEntity~List~RouteResponse~~
        +updateRoute(Long, CreateRouteRequest) ResponseEntity~RouteResponse~
        +deleteRoute(Long) ResponseEntity~Void~
        +getAllRoutes() ResponseEntity~List~RouteResponse~~
    }

    class ReservationController {
        -IReservationService reservationService
        +createReservation(Long routeId, ReservationRequest) ResponseEntity~ReservationResponse~
        +cancelReservation(Long) ResponseEntity~Void~
        +getRoutePassengers(Long) ResponseEntity~List~PassengerResponse~~
    }

    class VehicleController {
        -IVehicleService vehicleService
        +createVehicle(CreateVehicleRequest) ResponseEntity~VehicleResponse~
        +getVehicle(Long) ResponseEntity~VehicleResponse~
        +updateVehicle(Long, CreateVehicleRequest) ResponseEntity~VehicleResponse~
        +deleteVehicle(Long) ResponseEntity~Void~
    }

    AuthController --> IAuthService : uses
    ProfilController --> IProfilService : uses
    RouteController --> IRouteService : uses
    ReservationController --> IReservationService : uses
    VehicleController --> IVehicleService : uses


````

# **Design Patterns**

 ````mermaid

classDiagram
    class NotificationStrategy {
        <<interface>>
        +send(User, String) void
    }

    class EmailNotificationStrategy {
        -IEmailService emailService
        +send(User, String) void
    }

    class InAppNotificationStrategy {
        -INotificationService notificationService
        +send(User, String) void
    }

    class NotificationFactory {
        +createNotification(TypeNotification, String) Notification
    }

    class ReservationObserver {
        <<interface>>
        +onReservationCreated(UserRoute) void
        +onReservationCancelled(UserRoute) void
    }

    class EmailNotificationObserver {
        -IEmailService emailService
        +onReservationCreated(UserRoute) void
        +onReservationCancelled(UserRoute) void
    }

    class HistoricalObserver {
        -HistoricalRepository historicalRepository
        +onReservationCreated(UserRoute) void
        +onReservationCancelled(UserRoute) void
    }

    class ReservationSubject {
        -List~ReservationObserver~ observers
        +attach(ReservationObserver) void
        +detach(ReservationObserver) void
        +notifyReservationCreated(UserRoute) void
        +notifyReservationCancelled(UserRoute) void
    }

    NotificationStrategy <|.. EmailNotificationStrategy : implements
    NotificationStrategy <|.. InAppNotificationStrategy : implements
    
    ReservationObserver <|.. EmailNotificationObserver : implements
    ReservationObserver <|.. HistoricalObserver : implements
    
    ReservationSubject --> ReservationObserver : notifies

````

# **Security**

````mermaid

classDiagram
    class JwtTokenProvider {
        -String jwtSecret
        -Long jwtExpiration
        +generateToken(User) String
        +getUserIdFromToken(String) Long
        +validateToken(String) boolean
    }

    class JwtAuthenticationFilter {
        -JwtTokenProvider tokenProvider
        -CustomUserDetailsService userDetailsService
        +doFilterInternal(HttpServletRequest, HttpServletResponse, FilterChain) void
    }

    class CustomUserDetailsService {
        -UserRepository userRepository
        +loadUserByUsername(String) UserDetails
        +loadUserById(Long) UserDetails
    }

    class SecurityConfig {
        -JwtAuthenticationFilter jwtAuthFilter
        -CustomUserDetailsService userDetailsService
        +securityFilterChain(HttpSecurity) SecurityFilterChain
        +passwordEncoder() PasswordEncoder
    }

    class JwtAuthenticationEntryPoint {
        +commence(HttpServletRequest, HttpServletResponse, AuthenticationException) void
    }

    SecurityConfig --> JwtAuthenticationFilter : configures
    SecurityConfig --> CustomUserDetailsService : uses
    JwtAuthenticationFilter --> JwtTokenProvider : uses
    JwtAuthenticationFilter --> CustomUserDetailsService : uses
````

